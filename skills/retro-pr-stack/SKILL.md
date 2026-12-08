---
name: retro-pr-stack
description: "Analyze the full automated-development lifecycle of a PR (given as a link): commits, review comments, and issue modifications — and diagnose what went wrong at the skill-STACK level (pipeline bugs, rule violations, skill conflicts, rule contradictions). Reports evidence-backed findings and concrete proposed changes to the code-factory skills. Use after an orchestrated PR has run through its pipeline."
disable-model-invocation: true
---

# Retro PR Stack

## Overview

This skill is a **retrospective on the automated development lifecycle**, not on the code alone. It takes one PR link, reconstructs the full journey of its issue — pipeline stages, loop iterations, review rounds, label churn, commit rhythm — and answers a question no pipeline stage asks:

**What does this PR's journey reveal about the skills and rules that produced it, and what should change?**

The subject of analysis is the **stack**: `issue-orchestrator`, the stage skills it runs (whatever `config.yaml` maps labels to), their rules, and the `config.yaml` pipeline definition itself. The PR is the artifact; the stack is what gets improved.

## Invocation

The user provides a **PR link** — the argument is mandatory:

- `https://github.com/<owner>/<repo>/pull/<number>` — the full URL (preferred; carries repo and PR number)
- `#<number>` / `<number>` — PR number in the current repository

If no PR link is provided, ask for one and stop. Never guess a PR from the current branch — this skill analyzes a specific lifecycle, not "whatever is checked out".

Resolve the link once, up front, and reuse the values:

```bash
gh pr view <url> --json number,title,url,state,headRefName,baseRefName,createdAt,updatedAt,mergedAt,closedAt,author,labels,additions,deletions,changedFiles,body,commits
gh repo view --json nameWithOwner
```

Record: `owner`, `repo`, `pr`, `issue` (see below), `branch`, `base`.

This skill is **read-only by default**: it never comments on the PR, never touches labels, and never edits skills. It produces one report and proposes changes; applying them is a separate decision (see `Deliverable`).

## The Lifecycle Model (read from config at runtime)

**`config.yaml` is the single source of truth for the pipeline.** This skill never assumes a specific flow — it reads the config and derives everything from it. The pipeline can change (stages added/removed/renamed, loops rebalanced, new skills mapped) and this skill keeps working without edits.

Read the config from the repo where the skills live. If analyzing a consumer repository that vendors the orchestrator, use the vendored copy. Resolve the path by searching for `config.yaml` under any `issue-orchestrator` directory:

```bash
find . -path '*/issue-orchestrator/config.yaml' -type f 2>/dev/null | head -1
```

From the config, extract and hold these values for the rest of the run:

| Config key | What it gives you |
|------------|-------------------|
| `labels.*` (each key) | Every stage label in the pipeline — the complete set of labels the orchestrator recognizes |
| `labels.*.skill` | Which skill runs at each stage |
| `labels.*.transitions` | Valid successors per stage per condition (success/failure) — the routing graph |
| `labels.*.loop` | Which stages carry a retry budget (`max_iterations`, `on_max_reached`) |
| `labels.*.count_stale_stage_failure` | Which stages use the ping-pong guard |
| `orchestrator.roles` | `in_progress`, `done`, `escalation` label names |
| `orchestrator.branch.forbidden` | Branch names the orchestrator must never commit to |
| `orchestrator.branch.integration` | The branch naming pattern (used to resolve issue from PR) |
| `global_transitions` | Fallback routing for labels without their own transitions |

**Do not hard-code any label name, skill name, branch name, or loop budget in your analysis.** Every value comes from the config you just read. If the config says stage `X` runs skill `Y`, that is the truth — even if a previous run of this skill saw a different mapping.

## Process

### Phase 1 — Reconstruct the Lifecycle

Goal: a complete, timestamped event timeline. Load everything in ONE batched shell call per source; do not re-fetch what is already in context.

**1. Resolve the issue.** In order: `closingIssuesReferences` from the PR JSON → `Closes #N` / `Fixes #N` in the PR body → the branch naming pattern from config (`orchestrator.branch.integration` — extract the issue number from the branch name using the pattern). If the PR has no linked issue, say so — lifecycle analysis degrades to PR-only mode and every issue-derived finding is marked as such.

**2. Pull the evidence** (one batched call; adjust `--repo` when analyzing another repository):

```bash
gh pr view <url> --json number,title,state,headRefName,baseRefName,createdAt,updatedAt,mergedAt,closedAt,additions,deletions,changedFiles,commits,reviews,comments,labels,body \
&& gh issue view <issue> --json number,title,labels,body,createdAt,updatedAt,state \
&& gh api repos/{owner}/{repo}/issues/<issue>/events --paginate --jq '.[] | {event, actor: .actor.login, label, created_at}' \
&& gh api repos/{owner}/{repo}/issues/<issue>/comments --paginate --jq '.[] | {created_at, author: .user.login, body}' \
&& gh api repos/{owner}/{repo}/pulls/<pr>/comments --paginate --jq '.[] | {created_at, author: .user.login, path, body, in_reply_to_id}' \
&& git log <base>..<branch> --oneline --reverse --format='%h %ad %s' --date=iso 2>/dev/null || true
```

Facts about the `gh` CLI you must not trip on:

- `--json comments` returns conversation comments only — **review comments (inline, attached to code lines) require the `pulls/<pr>/comments` API call above** (cli/cli#11477).
- Label add/remove history lives in issue **events** (`event: labeled` / `event: unlabeled` with a `label` field), not in the issue's current `labels`.
- All list endpoints paginate; always pass `--paginate`.

**3. Build the timeline.** Merge every source into one ordered list of events: issue created, each label add/remove, each loop-comment rewrite (from issue comments and body history), each review (state + timestamp), each inline review comment, each commit (from `commits[].oid` + message), PR opened/merged/closed. The timeline is the backbone of every later finding — a finding you cannot place on the timeline does not get reported.

**4. Reconstruct stage attempts.** For each attempt, determine: stage label → skill that ran → outcome (from the next label transition and review/STAGE_RESULT evidence) → loop counter value before/after. Compare against what config's transitions predict; **every divergence between actual and configured routing is itself a finding** (orchestrator deviation or misconfiguration).

### Phase 2 — Diagnose

Run the catalog (see `references/diagnosis-catalog.md` for the full check list). For each dimension: analyze, and record either **zero findings** (clean — say so) or findings with evidence. Do not force findings; a clean PR produces a short, boring report, and that is a valid result.

- **D1. Pipeline health** — loop counts vs `max_iterations`, escalations, ping-pong cycles (check→fail→fix→check bounce), stage attempts per skill, time per stage.
- **D2. Commit hygiene** — fixup-on-fixup commits (same file/churn re-edited across attempts), revert commits, commits outside any configured stage, scope creep (changes no stage's skill authorizes), churn ratio (rework volume vs final diff).
- **D3. Review outcomes** — which reviews failed and why; recurring finding themes across attempts; findings that were flagged, "fixed", and re-flagged (fix quality); reviewer verdicts vs final merged state.
- **D4. Issue trajectory** — label churn count and direction (backward transitions), body modification history (scope changes mid-flight), loop-comment integrity (stage mismatch, counter resets that should not have happened).
- **D5. Rule violations** — every rule the stack is supposed to enforce, checked against observed behavior: branch guardrail (commits on branches listed in config `orchestrator.branch.forbidden`), label replacement (a consumed stage label surviving alongside its successor), the in-progress pickup guard (config `orchestrator.roles.in_progress`), unexpanded `<n>` placeholders in labels/branches/commits, transitions not listed in config, escalation applied outside loop-limit exhaustion (config `orchestrator.roles.escalation`).
- **D6. Circular conflicts** — two skills whose instructions or outputs fight each other (e.g., a hardening skill's required output contradicts a later cleanup skill's rules); stage A bouncing into stage B that immediately bounces back; a rule in one skill that another skill's required behavior breaks. Identify the skills by looking up config `labels.*.skill` for the stages involved.
- **D7. Rule contradictions** — two rules in different skills (or in a skill vs config) that cannot both be satisfied, with evidence from this PR's history of one being violated to satisfy the other.

### Phase 3 — Synthesize Recommendations

For each finding, propose the **concrete change to the stack**: which file(s), what edit, and why. Recommendations must be actionable diffs or precise prose changes — "tighten the prompt" is not a recommendation; "add rule X to skills/Y/SKILL.md section Z" is. Order by impact: findings that explain wasted loop iterations or failed reviews come first.

Every recommendation must state its **evidence anchor** — the exact timeline event(s) that justify it. A recommendation without evidence is a hunch; mark it as such or drop it.

### Phase 4 — Report

Produce the report (see `references/report-format.md`). Deliver it to the user in the conversation. **By default this is the end of the skill** — the stack changes are proposed, not applied. Only if the user explicitly asks to apply them, edit the named skill/config files and show the diffs before finishing.

## Evidence Rules

1. **Every finding cites evidence.** File, label, comment URL, commit SHA, loop-comment value, or timeline event — something the reader can verify independently.
2. **Quote, don't paraphrase.** When evidence is text (a review comment, a rule, a commit message), quote the exact fragment.
3. **Severity is pipeline cost, not vibes.** Critical = the lifecycle demonstrably wasted work (loop exhaustion, escalation, rework cycles, contradictory rules forced a violation). Major = one significant waste or violation. Minor = hygiene drift that did not yet cost.
4. **Clean dimensions are reported as clean.** "D6: no circular conflicts found" is a result, and it builds trust in the findings that are.
5. **Distinguish stack-level from code-level.** If the PR's code has a bug but the stack behaved correctly, note it in passing — this skill's output is about the stack. Code bugs found during analysis go to the PR owner, not into stack recommendations.

## Boundaries

- Read-only against GitHub and git by default (see above).
- Never modify the PR, its issue, or its labels as part of analysis.
- Never attribute findings to a person — the subject is skills and rules, not authors.
- If the target repository is not this stack (the repo uses the orchestrator but does not contain the skills), analyze against the skills in THIS repository's `skills/` directory and say which version they came from.

## Error Handling

- If the PR link does not resolve: report the error and stop — do not fall back to the current branch's PR.
- If no linked issue exists: continue in PR-only mode; skip D4 and mark issue-derived dimensions as "no issue context".
- If the repo has no `config.yaml` for the orchestrator: report the error and stop — without config there is no pipeline to analyze against. Do not guess at stage names or routing.
- If `gh` is not authenticated or the API fails: report which call failed and stop; do not guess at missing data.