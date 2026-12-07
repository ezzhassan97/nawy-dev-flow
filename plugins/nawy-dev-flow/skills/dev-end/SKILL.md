---
name: dev-end
description: Finishes a piece of product work started with /dev-start, run as /dev-end with the folder name. Runs the repo checks, completes the Jira story from what was built, pushes the branches, opens one PR per repo into the PR branch with only your reviewer, links the PRs to each other and to the story, moves the story to review, messages the reviewer on Slack, then removes the copies. Never merges. Use when the user says the work is done, ship it, push it, open the PRs or send it for review.
argument-hint: <folder>
---

# /dev-end <folder>

Settings: `dev-flow.json` in the workspace named in `~/.nawy-dev-flow`. Run every command from the workspace. Follow
`rules` throughout.

Invoking it is the user's go-ahead to push, open the PRs and message the reviewer. It is never a go-ahead to merge,
approve, or push to a protected branch (`branches.protected`).

Every git or gh command that talks to GitHub runs with `export GH_TOKEN=$(gh auth token --user <github.account>)` in
the same shell (another account gets "Repository not found"; never `gh auth switch`).

## 1. What is being shipped

`.worktrees/<folder>-<repo>` for each repo: the branch, the story key from it, and per repo the commits and changes
against `origin/<base>`. A repo with nothing on the branch gets no push and no PR. Each repo's PR branch is its own
`repos[].pr`, else `branches.pr`; its base is `repos[].base`, else `branches.base`.
The `migrations.repo` copy exists with new files in `migrations.dir` → the work has a schema change (the user
confirmed it; it ran on the local database) → it also gets the migration PR (step 4b).

## 2. Ready to push

1. Unsaved changes → commit them: `<KEY>-<n>: <what changed>`. Never commit `.env` or other secrets.
2. Run the repo's `checks` in each copy; fix what fails before going on. Formatters and `--fix` linters: only on the
   branch's own files (`git diff --name-only origin/<base>...HEAD`), never the whole repo; formatting changes →
   commit `<KEY>-<n>: lint and format`. A check that already failed on `<base>` before this work → say so, don't fix
   unrelated code.
2b. Review the branch before anyone else does: `/code-review` (from the `mattpocock-skills` plugin when installed,
   else the built-in one) over each repo's diff against its PR branch. Fix what is a real bug or breaks the repo's
   own rules (its `AGENTS.md`/`CLAUDE.md`); list the rest, with why it stays, under Notes for the reviewer.
3. **Stop and ask the user** before going on if any of these holds:
   - a database schema change (a migration, a new or changed table, column or index) they have not confirmed;
   - a change to shared code they have not seen.
4. Conflicts with each repo's PR branch: `git fetch origin` (with the `GH_TOKEN` below, or the check runs against a
   stale branch) then `git merge-tree --write-tree --name-only origin/<pr> HEAD`.
   They are **not** resolved here, and the PR branch is never merged into this one: list the files under Notes for
   the reviewer and tell the user.

## 3. The Jira story

Complete it as `../dev-setup/references/story.md` says, from what was actually built (the diffs and this session).
Fill the Code Reviewer, due date or release if missing.

## 4. Push and open the PRs

Per repo with commits: `git push -u origin <branch>`.

An open PR for the branch already exists → the push updated it; refresh its description. Otherwise:
`gh pr create --repo <github> --base <the repo's PR branch> --head <branch> --title "<KEY>-<n> <Story title>"
--reviewer <review.github, comma-separated> --body …`. Open the migration PR first when there is one (4b), then the
backend's, then the others, then edit the earlier descriptions so every PR links every other. A PR from this branch
was merged before → open a new one (adjustments go in a new PR).

Description:
```
<One or two sentences: what this PR adds.>

**Linked PR:** <org/other-repo>#<n> — <merge order if it matters, e.g. merge the backend first>

## Depends on
- <org/migrations-repo>#<n> — adds <columns/tables>; it must deploy first, or <what fails>.

## Changes
### 1. <Area>
1. <Concise point>
   1. <Detail>

## Notes for the reviewer
1. <Merge order, conflicts with <pr> (files), schema changes (exact SQL), shared code touched, what was not tested,
   code-review findings left as they are and why>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```
`## Depends on` only in a PR that needs another to deploy first (the backend, when there is a migration PR).

`review.removeAutoReviewers` → `gh pr view <n> --json reviewRequests` and remove everyone GitHub added who is not in
`review.github` (`gh pr edit <n> --remove-reviewer <login>`).

### 4b. Schema change → the migration PR

Only with `migrations` and a migration on the branch. It merges **first**: the backend depends on it.
1. Check it: the branch adds only migration file(s) under `migrations.dir` (plus an entity change when that repo has
   one), each with a working undo; `migrations.down` then `migrations.up` both pass on the local database.
2. Unsaved → commit `<KEY>-<n>: <what the migration adds>`; push it.
3. `gh pr create` into that repo's PR branch, `--reviewer` `migrations.reviewers` (else `review.github`), in the shape
   above: what it adds and for which feature, **Linked PR** to the others (merge this first), `## Changes` (tables,
   columns, indexes), `## Notes for the reviewer` (when it runs, the exact SQL of up and down, tested on a local
   copy). Remove auto-added reviewers who are not in that list.

Then move the story to `jira.statuses.review`: list its transitions and step through whatever leads there (some
workflows need two or three moves); tell the user which.

## 5. Tell the reviewer on Slack

Only when PRs were opened (not for a push that only updated one). `slack_send_message` to `review.slack.userId`:
```
*Pull request review:*
*<KEY>-<n> <Story title, exactly as in Jira>*
<One or two plain sentences: what this adds or fixes; the merge order when it matters.>

<Repo> PR: <link>
<Repo> PR: <link>
Story: <jira.site>/browse/<KEY>-<n>
```
Bold is Slack's single asterisks. Slack connector off → turn it on; not connected, or no `review.slack` → give the
user the message to paste.

## 6. Check, clean up, report

1. With `jira.developmentField`: read the story with that field; it should list the branch and the PRs (it can lag a
   minute; say so if it is still empty).
2. `node scripts/dev-flow.mjs end <folder>`: stops the copy's apps and removes the copies; it refuses while anything
   is unsaved or unpushed. A refusal is never worked around (no removing by hand): the copies stay, and the next
   /dev-start prunes them once their PRs are merged. The branch stays, so `/dev-start <folder> <branch>` resumes it.
3. Tell the user: the PR links, the story link, that the reviewer was messaged, and anything waiting on them
   (conflicts, the migration to deploy first, untested parts). Last line: the copies removed, or kept with `end`'s
   reason.
