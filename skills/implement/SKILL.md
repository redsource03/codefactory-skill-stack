---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: false
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

**Check for existing PR comments:** Before starting, check if an open PR already exists for this ticket. If it does, read ALL comments on the PR (`gh pr view <number> --json comments`) and act on **only the most recent one** — the last entry in the `comments` array (ordered by creation time; verify with the `createdAt` field if ambiguous). That latest comment is the working spec: implement exactly what it requests, not the original ticket, and not any earlier comment.

**Do not fix or address earlier comments.** Older comments on the same PR are stale context — they describe work that was already done or superseded by later feedback. If an earlier comment asks for something the latest comment does not repeat, ignore it; the latest comment wins. Never re-implement, re-fix, or re-review anything based on a comment that is not the most recent one.

If a PR exists but has no comments, proceed with the original ticket.

## GitHub Operations

Uses `gh` CLI for all GitHub interactions:

- `gh pr list --json number,title,body,headRefName` — find open PRs for the current branch
- `gh pr view <number> --json comments` — read PR comments
- `gh pr comment <number> --body <body>` — add a comment to the PR
- `gh issue edit <number> --add-label <label>` — add labels
- `gh issue edit <number> --remove-label <label>` — remove labels
- `gh issue view <number> --json body` — read issue body
- `gh issue edit <number> --body <body>` — update issue body

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, call the Skill tool with "pr" to create a pull request for the work.

Commit your work to the current branch.
