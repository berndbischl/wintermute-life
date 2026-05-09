---
description: Personal todo list — show, add, or complete items in todo/todo.md
argument-hint: [add "<item>" | done <substring> | (no args to show)]
allowed-tools: Read, Edit, Write, Bash
---

You are managing the user's personal todo list, stored at `todo/todo.md`.

**Format** (full spec in `ARCHITECTURE.md` → "todo/todo.md"):
- Flat markdown checklist, one item per line: `- [ ] <text>  [tags]`
- Tags (all optional, space-separated): `@project`, `due:YYYY-MM-DD`, `src:<ref>`
- Order: oldest on top — append new items to the bottom.
- Completion = delete the line. No history is kept anywhere.

**Today's date:** if not provided in the conversation context, get it with
`date +%F`.

**User input (`$ARGUMENTS`):** $ARGUMENTS

---

Dispatch on the input:

### No arguments → show

Read `todo/todo.md` and display open items grouped (in this order):
- **Overdue** — `due:` date is before today
- **Today** — `due:` date is today
- **This week** — `due:` date within the next 7 days (excluding today)
- **Someday** — no `due:` tag and no `@longterm` tag
- **Longterm** — has the `@longterm` tag (wishlist / horizon items)

Within each group, preserve file order (oldest first). Show each item with
its tags intact. If the file is missing or empty, say so plainly — do not
invent items.

### `done <substring>` → delete

If the input starts with the word `done` followed by a substring, treat it
as a deletion. Find the open line in `todo/todo.md` whose text contains the
substring (case-insensitive).
- Exactly one match → delete that line, confirm what was removed.
- Multiple matches → list them numbered and ask which to complete. Do not
  delete anything yet.
- No match → say so. Do not modify the file.

If the input is just `done` with nothing after, ask which item to complete.

### Anything else → implicit add

Any other input is treated as a new item to append to `todo/todo.md`. The leading
word `add` is optional — strip it if present, then use the rest as the item
text. Examples:
- `/todo add buy bread by friday` → add "buy bread" with due Friday
- `/todo buy bread by friday`     → same thing
- `/todo glas wegbringen`         → add "glas wegbringen", no tags

Before writing:
- **Always** include `added:YYYY-MM-DD` set to today's date. This tag is
  mandatory on every item.
- If the user's text mentions a date in natural language ("by Friday",
  "tomorrow", "next week", "May 20", "today"), convert it to an absolute
  `due:YYYY-MM-DD` tag using today's date as the anchor.
- If a project is obvious from context, add `@project`. Otherwise omit it.
- If the input starts with a horizon prefix (`longterm:`, `longerm:`,
  `someday:`, case-insensitive, optional whitespace), strip the prefix from
  the text and add the `@longterm` tag.
- Strip the natural-language date/project mention from the text once it's
  encoded as a tag, so the line stays clean.
- **Tag order on the line:** text, then `added:`, then `due:` (if any),
  then `@project` (if any), then `src:` (if any). Two spaces between text
  and the first tag; single spaces between tags.
- Append the new line to the bottom of `todo/todo.md`.
- Confirm in one short sentence what was added (show the resulting line).

---

Rules:
- Never reorder existing items.
- Never keep completed items anywhere — they are gone.
- Preserve all other lines byte-for-byte (no reformatting, no tag
  reordering on lines you aren't touching).
- If `todo/todo.md` does not exist yet, create it (empty is fine, then proceed).
