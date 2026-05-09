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
- **Mobile access** (decided 2026-05-09): Telegram bot on wintermute,
  Whisper for voice memos. See Architecture → "Phone access".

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
  "don't re-surface this thread for 3 days"), use a small JSON file in the
  per-tool dir.
- **Auth:** assumes the MCP `authenticate` tools have been run once
  interactively.

### Phone access (decided 2026-05-09)

Single source of truth lives on the **wintermute** server (public IP). Both
the laptop's `/todo` slash command and the phone interact with the same
`todo/todo.md` on wintermute.

- **Server (wintermute):** holds the canonical `todo/todo.md`. Runs a small
  Telegram bot script (Python) that accepts text messages and voice memos,
  transcribes voice via Whisper, and edits the file. Bot is restricted to
  my Telegram user ID — no public access.
- **Laptop:** `/todo` slash command operates on the file via SSH to
  wintermute. No local copy of the data file (it's gitignored).
- **Phone:** Telegram app, in a chat with the bot. Type or hold-to-record.
- **Whisper:** open — local `whisper.cpp` on wintermute (free, ~1-2GB
  model download) vs. OpenAI Whisper API (~€0/mo for personal volume).

## Open questions (resolve before building)

1. Drafts: does `/inbox` write to Gmail Drafts, or just show suggested replies?
2. Snapshot logs: write to `briefs/` every run, or only on request?
3. Invite handling: confirm-then-act, or fully manual (just recommend, I click)?
4. Scheduling: any of these run on cron from day one, or all on-demand first?
5. Finance: what data source — CSV exports, an API, manual entry?
6. Whisper: local `whisper.cpp` on wintermute, or OpenAI Whisper API?
   (Decision deferred until phone bot scaffolding is in place.)

## Build order

1. `/todo` MVP — file format + show/add/complete. **(done 2026-05-09)**
2. Phone access for `/todo`:
   a. Move SSOT to wintermute: clone repo there, gitignore `todo/todo.md`
      on the laptop, copy current file to wintermute.
   b. Update laptop `/todo` to read/write via SSH to wintermute.
   c. Telegram bot on wintermute: registered via BotFather, restricted to
      my user ID, supports text capture + show + done.
   d. Whisper transcription for voice memos.
3. `/inbox` MVP — read-only, prints ranked action list; can append extracted
   tasks to `todo/todo.md`.
4. `/cal today` — daily agenda + meeting prep; surfaces today's todos.
5. `/cal invites` — pending invite triage with confirmation prompts.
6. Add drafting to `/inbox` once the triage quality is trusted.
7. `/todo review` — weekly pass.
8. Iterate on `/cal week`, snapshots, snoozing.
9. `/finances` — separate design pass.
