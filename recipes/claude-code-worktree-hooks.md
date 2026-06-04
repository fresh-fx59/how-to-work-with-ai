# Claude Code: чиним «Cannot create agent worktree: not in a git repository»

Рецепт устраняет периодическую ошибку, которая возникает, когда агент
запускается с изоляцией в worktree (`isolation: "worktree"` у `Agent`, фоновые
и запланированные задачи).

## Симптом

```
Agent(<описание задачи>)
  Initializing…
  Error: Cannot create agent worktree: not in a git repository and no
  WorktreeCreate hooks are configured. Configure WorktreeCreate/WorktreeRemove
  hooks in settings.json to use worktree isolation with other VCS systems.
```

Ключевая примета — ошибка плавающая, «время от времени». Чаще всего у фоновых /
cron-агентов.

## Причина

При `isolation: "worktree"` Claude Code создаёт git-worktree **нативно**,
отталкиваясь от текущей рабочей директории (`cwd`) сессии-диспетчера. Если в
момент запуска агента `cwd` оказался **вне** репозитория (например, фоновая
сессия стартовала из `$HOME`, или cwd «уехал»), нативное создание worktree
падает с «not in a git repository». Фоллбэка нет — поэтому ошибка.

Лечится ровно тем, что предлагает само сообщение: зарегистрировать хуки
`WorktreeCreate` / `WorktreeRemove`. Когда они настроены, Claude Code зовёт их
вместо нативной логики — и worktree создаётся **независимо от cwd**.

## Контракт хуков

Подтверждён по бинарю Claude Code 2.1.x (а не угадан):

| | `WorktreeCreate` | `WorktreeRemove` |
|---|---|---|
| stdin | `{"hook_event_name":"WorktreeCreate","name":"<имя ветки/worktree>", ...}` — **без** `worktree_path` | `{"hook_event_name":"WorktreeRemove","worktree_path":"<абс. путь>"}` |
| что делает | создаёт worktree сам и **печатает его абсолютный путь в stdout** | удаляет worktree |
| код выхода | `0` — успех; ненулевой прерывает создание | всегда `0` — удаление best-effort, не должно блокировать сессию |

Два принципа, на которых держится надёжность:

1. **Репозиторий ищем через `$CLAUDE_PROJECT_DIR`, а не через `cwd`.** Эта
   переменная всегда указывает на корень проекта сессии, даже когда `cwd`
   «уехал» — то есть ровно в том случае, который мы и чиним.
2. **В stdout — только путь.** Весь служебный вывод `git` уводим в stderr,
   иначе Claude Code не распарсит путь к worktree.

## Установка

### 1. `~/.claude/hooks/agent-worktree-create.sh`

```bash
#!/usr/bin/env bash
# Claude Code WorktreeCreate hook (global).
#
# Fires when an agent is dispatched with worktree isolation but Claude Code's
# native git-worktree creation cannot run -- e.g. the dispatching session's cwd
# is not inside the repo, which surfaces as:
#   "Cannot create agent worktree: not in a git repository and no WorktreeCreate
#    hooks are configured."
# This hook creates the worktree with git and prints its absolute path, which is
# the entire contract Claude Code expects from a command WorktreeCreate hook.
#
#   stdin : {"hook_event_name":"WorktreeCreate","name":"<branch/worktree name>",
#            "cwd":"...","session_id":"...", ...}   (NB: no worktree_path on input)
#   stdout: absolute path of the created (or reused) worktree -- nothing else
#   exit  : 0 = success; non-zero aborts worktree creation.
#
# Repo is located WITHOUT relying on cwd (that's the failure being worked around):
# $CLAUDE_PROJECT_DIR (always set to the session's project root) is tried first.
# Worktrees are placed under ~/.claude/agent-worktrees/<repo>/<slug> so they never
# pollute the repo's own `git status`. Override the root with
# $CLAUDE_AGENT_WORKTREE_ROOT.
set -euo pipefail

err() { echo "agent-worktree-create: $*" >&2; }
git_top() { git -C "$1" rev-parse --show-toplevel 2>/dev/null; }

input="$(cat)"

name="$(printf '%s' "$input" | jq -r '.name // empty')"
[ -n "$name" ] || { err "no 'name' in hook input"; exit 1; }

# --- locate the repository (never via cwd) ----------------------------------
repo=""
if [ -n "${CLAUDE_PROJECT_DIR:-}" ]; then
  repo="$(git_top "$CLAUDE_PROJECT_DIR" || true)"
fi
if [ -z "$repo" ]; then
  cwd="$(printf '%s' "$input" | jq -r '.cwd // empty')"
  [ -n "$cwd" ] && repo="$(git_top "$cwd" || true)"
fi
if [ -z "$repo" ]; then
  self_dir="$(cd "$(dirname "$(readlink -f "$0")")" && pwd)"
  repo="$(git_top "$self_dir" || true)"
fi
[ -n "$repo" ] || { err "could not locate a git repo (CLAUDE_PROJECT_DIR='${CLAUDE_PROJECT_DIR:-}')"; exit 1; }

# --- derive a git-safe branch + a deterministic worktree path ---------------
branch="$(printf '%s' "$name" \
  | tr ' ' '-' \
  | sed -e 's#[~^:?*[]##g' -e 's#\\##g' -e 's#\.\.#.#g' -e 's#^/*##' -e 's#/*$##' -e 's#\.lock$##')"
[ -n "$branch" ] || branch="agent-worktree"

slug="$(printf '%s' "$branch" | tr '/' '-' | tr -cs 'A-Za-z0-9._-' '-' | sed -e 's#^-*##' -e 's#-*$##')"
[ -n "$slug" ] || slug="agent-worktree"

wt_root="${CLAUDE_AGENT_WORKTREE_ROOT:-$HOME/.claude/agent-worktrees}/$(basename "$repo")"
wt_path="$wt_root/$slug"
mkdir -p "$wt_root"

git -C "$repo" worktree prune 2>/dev/null || true

# --- idempotency: reuse an existing worktree --------------------------------
if git -C "$repo" worktree list --porcelain 2>/dev/null | grep -qxF "worktree $wt_path"; then
  printf '%s\n' "$wt_path"; exit 0
fi
existing="$(git -C "$repo" worktree list --porcelain 2>/dev/null \
  | awk -v b="refs/heads/$branch" '/^worktree /{p=substr($0,10)} $0=="branch "b{print p; exit}')"
if [ -n "$existing" ]; then
  printf '%s\n' "$existing"; exit 0
fi

# A non-worktree directory squatting the target path? sidestep it.
[ -e "$wt_path" ] && wt_path="${wt_path}-$$"

# --- create ------------------------------------------------------------------
# git's own progress chatter must go to stderr so stdout carries only the path.
if git -C "$repo" show-ref --verify --quiet "refs/heads/$branch"; then
  git -C "$repo" worktree add "$wt_path" "$branch" >&2   # attach existing branch
else
  git -C "$repo" worktree add -b "$branch" "$wt_path" >&2  # new branch off HEAD
fi

printf '%s\n' "$wt_path"
```

### 2. `~/.claude/hooks/agent-worktree-remove.sh`

```bash
#!/usr/bin/env bash
# Claude Code WorktreeRemove hook (global) -- counterpart to
# agent-worktree-create.sh. Tears down the worktree Claude is done with.
#
#   stdin : {"hook_event_name":"WorktreeRemove","worktree_path":"<abs path>", ...}
#   exit  : always 0 -- removal is best-effort and MUST NOT block the session
#           (mirrors Claude Code's native "removal failures don't block" rule).
set -uo pipefail

input="$(cat)"
wt_path="$(printf '%s' "$input" | jq -r '.worktree_path // empty')"
[ -n "$wt_path" ] || exit 0

# Capture the branch name WHILE the worktree still exists, for safe cleanup below.
branch=""
[ -e "$wt_path/.git" ] && branch="$(git -C "$wt_path" rev-parse --abbrev-ref HEAD 2>/dev/null || true)"

# Resolve the OWNING repo so `git worktree remove` finds its admin files. Prefer
# the session project dir; otherwise derive the main repo from the worktree's
# git-common-dir.
repo=""
if [ -n "${CLAUDE_PROJECT_DIR:-}" ]; then
  repo="$(git -C "$CLAUDE_PROJECT_DIR" rev-parse --show-toplevel 2>/dev/null || true)"
fi
if [ -z "$repo" ] && [ -e "$wt_path/.git" ]; then
  gcd="$(git -C "$wt_path" rev-parse --git-common-dir 2>/dev/null || true)"
  if [ -n "$gcd" ]; then
    case "$gcd" in /*) : ;; *) gcd="$wt_path/$gcd" ;; esac   # relative -> absolute
    repo="$(cd "$(dirname "$gcd")" 2>/dev/null && pwd || true)"
  fi
fi

if [ -n "$repo" ]; then
  git -C "$repo" worktree remove --force "$wt_path" 2>/dev/null || true
  git -C "$repo" worktree prune 2>/dev/null || true
  # Prune the throwaway auto-generated branch Claude names for isolated agents
  # (agent-<hexid>). `git branch -d` (NOT -D) refuses unmerged branches, so any
  # branch carrying real work -- and every named feature branch -- is preserved.
  case "$branch" in
    agent-[0-9a-f]*) git -C "$repo" branch -d "$branch" 2>/dev/null || true ;;
  esac
fi
# Belt-and-suspenders: ensure the directory is gone even if git refused.
[ -e "$wt_path" ] && rm -rf "$wt_path" 2>/dev/null || true
exit 0
```

### 3. Сделать исполняемыми

```bash
chmod +x ~/.claude/hooks/agent-worktree-create.sh \
         ~/.claude/hooks/agent-worktree-remove.sh
```

### 4. Зарегистрировать в `~/.claude/settings.json`

Добавляем блок `hooks` (остальные настройки не трогаем — **мёржим**, а не
заменяем файл). Без `matcher` — это значит «срабатывает всегда»:

```json
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/agent-worktree-create.sh\"",
            "timeout": 120,
            "statusMessage": "Creating agent worktree…"
          }
        ]
      }
    ],
    "WorktreeRemove": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/agent-worktree-remove.sh\"",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

Глобально (`~/.claude/settings.json`) фикс работает для **всех** проектов, потому
что репозиторий определяется на лету из `$CLAUDE_PROJECT_DIR`. Если нужен один
проект — положите скрипты и блок `hooks` в `<repo>/.claude/settings.json`.

## Проверка

```bash
# 1. pipe-тест из НЕ-git директории — имитируем сбойный сценарий.
cd ~   # не репозиторий
echo '{"hook_event_name":"WorktreeCreate","name":"feat/test","cwd":"'"$HOME"'"}' \
  | CLAUDE_PROJECT_DIR=/путь/к/репо bash ~/.claude/hooks/agent-worktree-create.sh
# Ожидаем в stdout ровно путь:
#   /home/<you>/.claude/agent-worktrees/<repo>/feat-test

# 2. Живой агент с изоляцией — должен отработать без ошибки и оказаться в
#    ~/.claude/agent-worktrees/<repo>/agent-<id>.
```

## Нюансы

- **Где теперь worktree.** Изолированные worktree агентов лежат в
  `~/.claude/agent-worktrees/<repo>/<slug>` и не засоряют `git status` самого
  репозитория. Корень переопределяется переменной `$CLAUDE_AGENT_WORKTREE_ROOT`.
- **Хук переопределяет нативное создание.** Стоит настроить `WorktreeCreate` —
  и Claude Code гонит через него **все** worktree-агентов, не только сбойный
  случай. Это нормально: создание идемпотентно (повторный запуск переиспользует
  существующий worktree).
- **Удаление веток безопасное.** Remove-хук удаляет только одноразовые ветки
  вида `agent-<hex>` и только через `git branch -d` (merge-safe, **не** `-D`).
  Именованные ветки (`feat/...`) и любая незамёрженная работа сохраняются.
- **Перезапуск не нужен.** Правка `~/.claude/settings.json` подхватывается
  живой сессией. Посмотреть/выключить хуки можно командой `/hooks`.

---

_Проверено на Claude Code 2.1.162._
