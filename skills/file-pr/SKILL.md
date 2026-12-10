---
name: file-pr
description: File a concise pull request. Use when the user asks to file, open, or create a PR.
---

# File PR

Before filing, check whether a PR for this branch already exists
(`gh pr view`). If one does, don't open another: update its title and
description if this work changed what it does, keep any `## Council review`
section, and link it.

Find the base branch instead of assuming one: the existing PR's base, else the
repository default (`gh repo view --json defaultBranchRef`). Review the diff
against it to make sure its contents match the goal.

If the change matches the cross-cutting list in the `blast-radius` skill, run
`blast-radius` before opening the PR, unless a `blast-radius` or `council` pass
already ran on this diff. Skip it for small, isolated, or cosmetic changes. Fix
the risks it confirms before filing. If its safety fact stayed unproven, say so
in one line in the description.

PR titles usually become commit messages, so follow the repository's title
conventions. Look at recently merged PRs and Git history for examples. Prefer a
concise, human-readable title that explains why the change matters:

BAD

> ❌ perf(server): negotiate permessage-deflate on the websocket

GOOD

> ✅ perf(server): cut websocket frame size by 70%+ with gzipping

Open the description with a simple explanation of the problem based on the
user's original prompt, then briefly explain the solution. Do not lead with an
implementation inventory:

BAD

> ❌ Removed implicit workspace carry-over from every "new thread" entry point (cmd+n / cmd+shift+o, sidebar v1/v2 buttons, command palette). New threads inherit only the project from context; branch, worktree, and env mode always come from the configured defaults. Deleted buildContextualThreadOptions, startNewThreadInProjectFromContext, and the v1 sidebar's seed-context machinery.

GOOD

> ✅ My "new worktree" default was ignored when starting new threads on existing worktrees. Super unintuitive. Now your preferences always apply.

Write in the user's voice only when the user reported the problem. Otherwise
state the problem plainly; don't invent a complaint.

End with one line on how the change was verified: the tests or checks that ran,
or the manual repro. Say what couldn't be verified.

Before submission:

- Check the title, description, quotes, and attachments for secrets and private
  details.
- Make sure no scratch files (repro scripts, logs, `blast-radius` proof scripts)
  are staged or committed, and that the branch is pushed.

Open a real PR rather than a draft so review bots run. If `gh pr create` fails
because the GraphQL rate limit is used up, open it through REST with
`gh api repos/<owner>/<repo>/pulls -f title=... -f head=... -f base=... -F body=@<file>`.

Do not post a follow-up PR comment unless it serves the user's request. When a
comment is needed, use the `leaving-pr-comments` skill.
