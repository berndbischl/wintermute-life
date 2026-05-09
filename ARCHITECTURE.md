# Architecture

How wintermute-life is wired together. This is the stable-structure doc —
update it when the layout, formats, or wiring change. For roadmap and
in-flight decisions, see `PLAN.md`.

## Directory layout

Each tool gets its own top-level directory for its data files. Code (slash
command definitions) lives under `.claude/commands/`; user data lives in the
per-tool dirs.

```
.
├── .claude/
│   └── commands/         # Slash command definitions (one .md per command)
├── CLAUDE.md             # Auto-loaded index for Claude Code sessions
├── README.md             # Human-facing orientation
├── PLAN.md               # Roadmap, decisions, open questions
├── ARCHITECTURE.md       # This file
└── todo/
    └── todo.md           # User's todo list
```

Future additions (per `PLAN.md` build order):
- `inbox/briefs/YYYY-MM-DD-*.md` — dated snapshots from `/inbox`.
- `cal/briefs/YYYY-MM-DD-*.md` — dated snapshots from `/cal`.
- `finances/` — finance data + reports.
- A tool that needs cross-run state puts it in its own dir (e.g.
  `inbox/state.json`), not in a shared `state/` location.

## Slash commands

### What they are (and what they are not)

Claude Code lets you define **slash commands** — user-authored prompts stored
as markdown files in `.claude/commands/<name>.md`. When you type `/<name>` in
a CC session, CC reads that file, substitutes `$ARGUMENTS` with whatever you
typed after the command, and sends the resulting text to the agent as a user
prompt. The agent then uses its tools (Read, Edit, Bash, MCP servers, etc.)
to do whatever the prompt describes.

**Slash commands are not skills.** Skills are pre-built capability bundles
that ship with Claude Code or are installed as plugins (e.g. the
`security-review`, `system-package-manager`, `schedule` skills that may
appear in your session). The agent knows about all available skills all the
time and may invoke them on its own. Slash commands only fire when *you*
type them — they are your per-project shortcuts.

| Aspect           | Slash command                | Skill                                 |
|------------------|------------------------------|---------------------------------------|
| Where it lives   | `.claude/commands/<name>.md` | Installed package / plugin            |
| Who triggers it  | You (`/<name>`)              | You (`/<name>`) or the agent itself   |
| What it is       | A prompt template            | A capability bundle (scripts + docs)  |
| Agent awareness  | Only when typed              | Always (listed in the system prompt)  |
| Scope            | This repo                    | User-wide / plugin-wide               |

Every tool we build in wintermute-life is a slash command.

### File format

```yaml
---
description: <one-line description shown in /help>
argument-hint: <example arg shape>
allowed-tools: Read, Edit, Write, Bash    # pre-approved tools (no permission prompt)
---

<prompt body — Markdown, with $ARGUMENTS substituted at invocation time>
```

`allowed-tools` is a convenience: tools listed there run without asking for
permission each time. Anything not listed still works but will trigger the
usual approval prompt.

### How `/todo` works end-to-end

Concrete walk-through of one invocation:

1. You type `/todo add buy bread by friday` in a CC session.
2. CC opens `.claude/commands/todo.md`, replaces `$ARGUMENTS` with the
   string `add buy bread by friday`, and hands the resulting prompt to the
   agent as if you had typed it.
3. The agent reads the prompt, dispatches on the first word (`add`), runs
   `date +%F` to learn today's date, parses "by friday" into
   `due:2026-05-15`, strips that phrase from the text, and uses the `Edit`
   tool (pre-approved via `allowed-tools`) to append
   `- [ ] buy bread  due:2026-05-15` to the bottom of `todo/todo.md`.
4. The agent prints a one-line confirmation. The session continues.

The same flow applies to `/todo` (no args → read `todo/todo.md`, group by due
date, print) and `/todo done <substring>` (read, find one matching line,
delete with `Edit`, confirm). The command itself never touches Gmail,
Calendar, or any external system — it is purely local file editing plus
some natural-language interpretation by the agent.

### Adding a new slash command

1. Create `.claude/commands/<name>.md` with the frontmatter above.
2. Write the prompt body so the agent can self-dispatch on `$ARGUMENTS`.
3. List the tools it needs in `allowed-tools` to skip permission prompts
   for the routine ones. MCP tools (Gmail, Calendar, Drive) are listed as
   `mcp__<server>__<tool>`.
4. New commands are picked up immediately; tab-completion may need a fresh
   CC session.

## File formats

### `todo/todo.md`

Flat markdown checklist. One item per line.

```
- [ ] <text>  [tags...]
```

**Tags** (space-separated):

| Tag                 | Required | Meaning                                              |
|---------------------|----------|------------------------------------------------------|
| `added:YYYY-MM-DD`  | yes      | date the item was added (set automatically on add)   |
| `due:YYYY-MM-DD`    | no       | absolute due date                                    |
| `@longterm`         | no       | reserved: wishlist / horizon item, gets its own group in show |
| `@<project>`        | no       | any other `@`-tag is a free-form project label        |
| `src:<ref>`         | no       | back-reference (e.g. `src:gmail/<thread-id>`)        |

`@longterm` is auto-added when input to `/todo add` starts with a horizon
prefix (`longterm:`, `longerm:`, `someday:`, case-insensitive).

**Tag order on the line:** text, then `added:`, then `due:`, then
`@project`, then `src:`. Two spaces between text and the first tag;
single spaces between tags.

**Example:**

```
- [ ] Reply to Jana about Q3 budget  added:2026-05-09  due:2026-05-15  @work  src:gmail/abc123
```

**Rules:**
- Order: oldest on top. New items appended to the bottom.
- Completion: delete the line. **No history is kept anywhere** — neither in
  `todo/todo.md` nor in a sibling `done.md`. Decided 2026-05-09; rationale is that
  completed items add noise without value, and `git log` is sufficient if
  recovery is ever needed.
- Hand-editable: any tool that writes to `todo/todo.md` must preserve other lines
  byte-for-byte and never reorder existing items.

## Data sources (MCP)

- **Gmail MCP** — used by `/inbox`. Read unread, search threads, draft replies.
- **Google Calendar MCP** — used by `/cal`. Read events, manage invites.
- **Google Drive MCP** — used by `/cal` for meeting prep (linked docs).

Each requires a one-time interactive `authenticate` call.

## Data flow between tools

```
Gmail ──→ /inbox ──┬──→ ranked action list (terminal)
                   └──→ append tasks to todo/todo.md  (with src:gmail/<id>)

Calendar ──→ /cal today ──→ daily brief, surfacing today's todo/todo.md items

todo/todo.md ←──── /todo (show / add / done)
```

## State

Stateless by default. If a tool needs to remember something across runs (e.g.
"don't re-surface this thread for 3 days"), it puts a JSON file in its own
per-tool directory (e.g. `inbox/state.json`) — not in a shared location. No
database.
