# wintermute-life

Personal AI-assist tools (slash commands) for managing email, calendar, todos,
and finances. Built on Claude Code with the Gmail / Calendar / Drive MCP
servers.

## Where to look first

- **`PLAN.md`** — current roadmap, build order, open questions, decisions log.
  Read this first when planning new work or picking up where we left off.
- **`ARCHITECTURE.md`** — directory layout, file formats (incl. `todo/todo.md`
  spec), MCP dependencies, data flow between tools. Read before changing
  structure or adding a tool.
- **`README.md`** — human-facing orientation; OK to skip if you've already
  read the two above.

## Conventions

- Slash commands live in `.claude/commands/<name>.md`.
- User-data files live in per-tool directories: `todo/todo.md`,
  `inbox/briefs/`, etc. Plain markdown, hand-editable.
- Personal-tooling project — favor small, direct slash commands over
  frameworks. Defer cron until an on-demand command has proven useful.
