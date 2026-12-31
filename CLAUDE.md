# wintermute-life

Personal AI-assist tools (slash commands) for managing email, calendar, todos,
and finances. Built on Claude Code with the Gmail / Calendar / Drive MCP
servers.

## Where to look first

- **`ARCHITECTURE.md`** — directory layout, file formats (incl. `todo/todo.md`
  spec), MCP dependencies, data flow between tools. Read before changing
  structure or adding a tool.

## Conventions

- Slash commands live in `.claude/commands/<name>.md`.
- User-data files live in per-tool directories: `todo/todo.md`,
  `inbox/briefs/`, etc. Plain markdown, hand-editable.
- Personal-tooling project — favor small, direct slash commands over
  frameworks. Defer cron until an on-demand command has proven useful.
