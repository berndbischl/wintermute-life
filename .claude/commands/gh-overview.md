---
description: GitHub overview — list repos across personal + slds + mlr-org, written to gh-overview/repos.md
argument-hint: [--archived] [--topic <name>]...
allowed-tools: Read, Write, Bash
---

You are generating a GitHub overview of all repositories across three scopes:

- The authenticated `gh` user's personal account
- The `slds` organization
- The `mlr-org` organization

Output: full markdown table written to `gh-overview/repos.md`, plus a short
summary printed to the terminal.

**User input (`$ARGUMENTS`):** $ARGUMENTS

---

### Argument parsing

- `--archived` → include archived repos (default: exclude them).
- `--topic <name>` → only include repos that have this GitHub topic.
  Repeatable; if passed multiple times, a repo must have **all** listed topics
  (AND semantics).
- No args → all non-archived repos, no topic filter.

If the input contains anything that isn't a recognized flag, stop and ask the
user to clarify — do not guess.

### Pre-flight

Run `gh auth status`. If not authenticated, stop and tell the user to run
`gh auth login`. Do not proceed with the fetch.

### Fetch

For each of the three scopes, query `gh` with this field set:

```
gh repo list <owner> \
  --json name,nameWithOwner,description,visibility,isArchived,pushedAt,primaryLanguage,repositoryTopics,url \
  -L 1000
```

- Personal: omit `<owner>` so `gh` uses the authenticated user.
- slds: `gh repo list slds ...`
- mlr-org: `gh repo list mlr-org ...`

If a scope returns an error (no access, etc.), report it in the terminal
summary but continue with the other scopes.

### Filter (in-memory, after fetch)

- Drop `isArchived: true` unless `--archived` was passed.
- For each `--topic <name>` provided, keep only repos whose
  `repositoryTopics[].name` list contains that topic. Multiple `--topic`
  filters compose with AND.

### Sort & group

Group by scope in this order: Personal, slds, mlr-org. Within each group,
sort by `pushedAt` descending (most recently pushed first).

### Write `gh-overview/repos.md`

Create the `gh-overview/` directory if it doesn't exist (use `mkdir -p`).

File contents:

```
# GitHub overview

Generated <YYYY-MM-DD HH:MM> | filters: <args verbatim, or "none">

## Personal

| Repo | Visibility | [Archived] | Last push | Language | Topics | Description |
| ...  | ...        | ...        | ...       | ...      | ...    | ...         |

## slds

...

## mlr-org

...
```

Column rules:

- **Repo** — `[name](url)` (use `name`, not `nameWithOwner`, since the org is
  already in the section heading).
- **Visibility** — `pub` or `priv`.
- **Archived** — include this column **only** when `--archived` was passed.
  Value: `archived` for archived repos, blank otherwise.
- **Last push** — ISO date `YYYY-MM-DD` (drop the time).
- **Language** — `primaryLanguage.name`, or blank if null.
- **Topics** — comma-separated topic names, blank if none.
- **Description** — as-is, but escape `|` as `\|` and collapse newlines to
  spaces so the table row stays on one line.

Use absolute date for "Generated" — get it with `date "+%Y-%m-%d %H:%M"`.

If a section has no repos after filtering, write `_no repos match_` under the
heading instead of an empty table.

### Terminal summary

After writing, print to the terminal:

```
gh-overview written to gh-overview/repos.md
  Personal: <N> repos
  slds:     <N> repos
  mlr-org:  <N> repos
  filters:  <args or "none">
```

If any scope errored, append a line per error. Keep it short — the file is
the artifact.

---

Rules:

- Never modify `gh-overview/repos.md` partially — always rewrite the whole
  file from a fresh fetch.
- Do not invent repos or fields. If `gh` returns an empty list for a scope,
  report it as 0 repos.
- The file is regenerated on each run; do not try to merge with prior
  contents.
