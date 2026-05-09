# wintermute-life — Plan

AI-assisted tools to help organize life: email, calendar, finances. Built on top
of Claude Code (slash commands + MCP servers for Gmail, Calendar, Drive).

## Tools

### 1. Inbox triage & task extraction (`/inbox`)

**Goal:** turn an unread Gmail backlog into a short, prioritized list of *what
actually needs my attention* — and pull out concrete tasks/deadlines hiding
inside threads.

Behavior:
- Pull unread + recent (last N days) from Gmail.
- Classify each thread: `action-needed` / `fyi` / `noise`.
- For `action-needed`: extract the ask, deadline, who's waiting, suggested
  reply (or draft).
- Output a single ranked list — most important first.
- (Stretch) Auto-archive obvious noise (newsletters, receipts) with a one-line
  digest.

Open: do we want it to actually *send* drafts to Gmail's drafts folder, or just
print suggestions inline?

### 2. Calendar & invite manager (`/cal`)

**Goal:** stop letting invites pile up; keep the week legible.

Sub-commands or modes:
- `/cal today` — today's agenda + per-meeting prep (links to prior emails,
  Drive docs with the attendees).
- `/cal week` — week-ahead view; flag conflicts, back-to-backs, no-lunch days.
- `/cal invites` — list pending invites; for each: summarize what it is, who
  else is going, whether it conflicts, and recommend accept / decline / propose
  new time. Acts on my confirmation.
- (Stretch) detect meetings that should've been an email.

Open: how aggressive should auto-decline be? (default: never act without
confirmation.)

### 3. Todo / life planner (`/todo`)

**Goal:** a single home for everything I need to do — fed by `/inbox` task
extraction, surfaced by `/cal` daily briefs, reviewed weekly. Not a kanban
clone; a plain-text list an LLM can read, edit, and reason over.

Behavior:
- `/todo` — show open items, grouped (today / this week / someday / blocked).
- `/todo add "..."` — capture a new item; LLM tags project, urgency, deadline.
- `/todo review` — weekly pass: what's stale, what's overdue, what to drop.
- Items written by `/inbox` (extracted tasks) land here automatically with a
  link back to the source email.
- **Mobile access** (planned): be able to add items and see the list from my
  phone, away from the laptop. Mechanism is open — see Open Questions.

Storage and format: see `ARCHITECTURE.md` → "todo/todo.md". Decided
2026-05-09: flat checklist, lightweight inline tags, oldest on top,
completion = delete. Each tool gets its own top-level dir for data.

### 4. Finance analyzer (`/finances`) — later

**Goal:** periodic check-in on spending, subscriptions, anomalies.

Deferred until tools 1 + 2 are working. Open question on data source — bank
exports (CSV in this repo)? something else? Will revisit.

## Architecture

- **Invocation:** slash commands stored in `.claude/commands/`. Start
  on-demand; promote to scheduled (`schedule` skill) once a command earns its
  keep.
- **Output:** terminal by default. `/inbox` and `/cal` may also write a dated
  markdown snapshot under `briefs/YYYY-MM-DD-*.md` so we have a log to
  grep/review.
- **Data sources:** Gmail MCP, Google Calendar MCP, Google Drive MCP (already
  available in this harness).
- **State:** keep it stateless where possible. If we need persistence (e.g.
  "don't re-surface this thread for 3 days"), use a small JSON file in
  `state/`.
- **Auth:** assumes the MCP `authenticate` tools have been run once
  interactively.

## Open questions (resolve before building)

1. Drafts: does `/inbox` write to Gmail Drafts, or just show suggested replies?
2. Snapshot logs: write to `briefs/` every run, or only on request?
3. Invite handling: confirm-then-act, or fully manual (just recommend, I click)?
4. Scheduling: any of these run on cron from day one, or all on-demand first?
5. Finance: what data source — CSV exports, an API, manual entry?
6. Mobile access for `/todo`: how? Options to consider — (a) sync
   `todo/todo.md` via a cloud folder (Syncthing / Drive / Dropbox) and edit
   in any markdown app on the phone; (b) SSH from phone into the laptop and
   run `claude` remotely; (c) Claude on the web (claude.ai/code) pointed at
   the synced folder; (d) build a tiny web form / Telegram bot / iOS
   Shortcut that appends to the file.

## Build order

1. `/todo` MVP — file format + show/add/complete. (Backbone the others feed
   into.)
2. `/inbox` MVP — read-only, prints ranked action list; can append extracted
   tasks to `todo/todo.md`.
3. `/cal today` — daily agenda + meeting prep; surfaces today's todos.
4. `/cal invites` — pending invite triage with confirmation prompts.
5. Add drafting to `/inbox` once the triage quality is trusted.
6. `/todo review` — weekly pass.
7. Iterate on `/cal week`, snapshots, snoozing.
8. `/finances` — separate design pass.
