# how-to-work-with-ai
This project is intended for my personal interaction with coding agent.


# some links
[Superpowers](https://github.com/obra/superpowers) — use it on day by day basis with Claude Code. Brainstorm, PR review, spec writer.

# recipes
[Claude Code: чиним «not in a git repository» у worktree-агентов](recipes/claude-code-worktree-hooks.md) — фоновый / cron-агент с изоляцией в worktree падает «время от времени»? Хуки `WorktreeCreate` / `WorktreeRemove` в `~/.claude/settings.json` чинят это глобально. Контракт хуков сверен по бинарю Claude Code, скрипты — копипаст.

# highly recommended
[composio mcp](https://composio.dev/mcp-gateway) - Клод напрямую в Gmail, Slack, Notion, Figma — 500+ сервисов. Дочитал тред клиента → накидал ответ → обновил CRM → поставил напоминание. Один промт.


# not tested
[Get Shit Done](https://github.com/gsd-build/get-shit-done) — каждый агент стартует свежим, не путает контекст. Гоняю на длинных задачах — кейсы, разбор резюме, подготовка пакета по вакансии. День → пара часов.
Frontend-design — стоп слопным сайтам. Агент сначала принимает дизайн-решение и раскатывает его. Не помощник дизайнера. Замена.
Deep Research — 8-фазный ресёч с автовалидацией. Перед каждым брифингом — захожу на звонок зная компанию, основателей, раунды. Час в Crunchbase → отчёт со ссылками за 5 минут.

# tested, do not like

[oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex) - work badly for me. Doesn't fulfil the task. Needs setup and strict rules to work correctly. Observe only "go ahead" and "yes, proceed"
