---
name: dev-health
description: A read-only health check of a product's repos, run as /dev-health with an optional repo name - the architecture (where modules are shallow or tangled), likely bugs in recently changed code, refactors worth doing, and dead code (unused files, exports and dependencies), written up as one plain-language report with a short "do next" list. Never changes code, never files tickets or opens PRs without the user's OK. Use when the user asks for a code health check, tech debt, architecture review, dead code or cleanup list, bug scan, refactoring ideas, or "how healthy is the backend", or before planning a cleanup sprint.
argument-hint: "[repo]"
---

# /dev-health [repo]

Settings: `dev-flow.json` in the workspace named in `~/.nawy-dev-flow` (format: `../dev-setup/references/config.md`).
None → run /dev-setup first. No repo named → every repo in `repos`, one report each.

**Read-only, always.** Nothing here edits, formats, commits, pushes or files anything. It reads the main clone at the
latest base (`git -C <clone> fetch -q origin` then reads `origin/<base>`; the main clone's own branch is never
switched) or, when the user is mid-work, their `.worktrees/<folder>-<repo>` copy. Tools run without `--fix`.

The user is a product manager: write findings as what it means for the product and the squad, then the file.

## 1. Architecture

Run `/improve-codebase-architecture` (from the `mattpocock-skills` plugin) on the repo: it surveys for shallow
modules worth deepening and writes its own report. Keep its top candidates (at most 5): module, the problem in one
line, what deepening it would make easier. It may want to grill the user on one candidate: offer that, don't start it.

Optional, when the user wants a picture: the `archify` skill's Code Analysis mode for a map of the modules, coupling,
cycles and hotspots; save the HTML next to the report and link it.

No `mattpocock-skills` → read the folder structure and the largest, most-imported modules yourself and say which
skill would do it better.

## 2. Likely bugs

1. Hot spots: the files changed most in the last 90 days
   (`git log --since=90.days --name-only --format= origin/<base> | sort | uniq -c | sort -rn | head -20`) and the
   largest ones.
2. `/code-review` (mattpocock-skills, else the built-in one) over those files: real bugs only (a wrong condition, an
   unhandled error, a race, a query without a limit), each with the file and line and how it would show up for a
   user.
3. A finding that looks real but needs proof → `/diagnosing-bugs` to confirm the root cause. Unconfirmed ones are
   listed as "to check", never as bugs.

## 3. Refactors and dead code

- **Dead code** (TypeScript/JavaScript repos): `npx knip --reporter markdown` in the clone, read-only (never `--fix`).
  The first time, say it downloads knip from npm and get the user's OK. It lists unused files, exports, dependencies
  and devDependencies. Check a few by hand (dynamic imports, framework entry points, decorators make false positives)
  and mark each line "safe to delete" or "check first".
- **Refactors**: the biggest files (`git ls-files | xargs wc -l | sort -rn | head -15`), functions far longer than
  the repo's norm, copy-pasted blocks, and the architecture candidates from step 1. Each with the payoff in one line.
- **Hygiene**: TODO/FIXME count and the oldest ones (`git grep -n -E "TODO|FIXME"`), outdated dependencies with known
  issues if the package manager reports them (`npm outdated` / `yarn outdated`, read-only).

## 4. The report

One Markdown file per repo at `<health.out>/<YYYY-MM-DD>-<repo>.md` (default `<workspace>/outputs/health/`):

```
# <repo> health — <date>
Read at <base> @ <short sha>. Read-only: nothing was changed.

## In one minute
<3–5 bullets: the state, the biggest risk, the cheapest win.>

## Do next
| # | What | Why it matters | Size | Type |
<at most 8 rows, ordered by value for effort; Type = bug / refactor / cleanup / architecture>

## Architecture
## Likely bugs
## Dead code
## Refactors and hygiene
## How this was made
<the commands and skills used, what was skipped and why>
```

Then tell the user where it is and the "Do next" table. Turning a row into work: they say which, and it becomes a
story through `/dev-start` (or `/to-tickets` for a batch). Never create Jira issues, branches or PRs from here on your
own.
