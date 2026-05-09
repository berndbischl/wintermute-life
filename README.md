# wintermute-life

Personal AI-assist tools to organize life — email triage, calendar wrangling,
todo planning, finance check-ins. Each tool is a Claude Code slash command in
this repo.

## Tools

| Command      | Status   | What it does                                       |
|--------------|----------|----------------------------------------------------|
| `/todo`      | MVP      | Show / add / complete items in `todo/todo.md`      |
| `/inbox`     | planned  | Triage Gmail + extract tasks into `todo/todo.md`   |
| `/cal`       | planned  | Daily agenda, meeting prep, invite triage          |
| `/finances`  | later    | Spending check-in (deferred)                       |

## Prerequisites

- Claude Code with the Gmail, Calendar, and Drive MCP servers connected.
- Run each MCP's `authenticate` tool once interactively before first use of
  the email/calendar tools.

## Quickstart

```
/todo                              # show open items, grouped by due date
/todo add buy bread by friday      # natural-language date parsed to a tag
/todo done bread                   # delete the matching line
```

## More

- `PLAN.md` — roadmap, build order, decisions, open questions.
- `ARCHITECTURE.md` — directory layout, file formats, MCP wiring.
