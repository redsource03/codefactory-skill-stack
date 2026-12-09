---
compatibility: opencode
name: issue-orchestrator
description: "Select an issue by trigger label, run a configured pipeline of stages (skills), manage GitHub labels and track loop failures via issue comments — never modify the issue body — and report results."
disable-model-invocation: false
---

# Issue Orchestrator

## Overview

This skill selects one issue by its trigger label, runs a configured pipeline of stages (each mapping to a skill), manages GitHub labels, tracks loop failures via issue comments, and reports results.

## Issue Body Is Off-Limits (Hard Rule)

**The orchestrator NEVER changes, updates, appends to, or truncates the issue body — in any circumstance.** The body belongs to whoever wrote the issue (humans and other skills). The orchestrator's only writes to an issue are labels and NEW comments.

- **Reads only:** `gh issue view <number> --json body` is a READ (the blocked-issue guard rail's mandatory body-text check). Never follow it with a write.
- **Forbidden commands:** `gh issue edit <number> --body ...`, `gh issue edit <number> --title ...`, and any other command that rewrites issue content. If a run feels the need to rewrite the body, the run is wrong.
- **Loop tracking never lives in the body.** Failed-loop counts are tracked via issue COMMENTS (see `Loop Tracking`); stage transitions are label changes and are NEVER commented on the issue.
- **Corrupted or missing body:** do NOT repair it, do NOT recreate a tracking block in it. The only body-reading use is the blocked-issue guard rail's body-text check; an empty or malformed body simply means no BODY blockers — the native-dependency check still runs (both checks are mandatory, in order, regardless of what either returns).
- If a previous orchestrator run corrupted an issue's body, leave it exactly as-is and note it in the run report for a human. Never "fix" the body.

It is designed to be invoked by a shell script that polls every N minutes. The skill itself has no polling knowledge — it selects one issue, processes it, and exits.

## Labels Are the Source of Truth

**The issue's label is the single source of truth for stage routing.** Read the issue's labels, compare them against the `labels` section of `config.yaml`, and that determines both which skill to run and which transition applies next.

**No hard-coded label names except two fixed contract labels** — `ready-for-human` and `in-progress`. These two names are precise, unambiguous, and stable; the skill may reference them directly. Everything else the orchestrator acts on is referenced in `config.yaml`:

- **Stage labels** — the keys of the `labels` section define the stages. Each entry's `skill`, `transitions`, and optional `loop` describe the stage. Adding a stage or renaming a label is a config-only change.
- **`ready-for-human` (done, fixed contract)** — the ONLY label meaning "awaiting human review." It ends the agent pipeline; no stage ever runs on an issue carrying it, and a native blocker carrying it is auto-unblocked (see `Blocked-Issue Guardrail`). `orchestrator.roles.done` and `blocked_guard.unblock_labels` in config name this same label.
- **Dependency base branches** — when an eligible issue has dependency blockers (native or body-text) that are done by auto-unblock but NOT merged (their `ready-for-human` work still awaits a human merge), its integration branch starts from the blocker's integration branch, and its PR targets that branch instead of `branch.base` (see `Blocked-Issue Guardrail`, step 4). `orchestrator.blocked_guard.dependency_base.enabled` switches this off.
- **`in-progress` (pickup guard, fixed contract)** — added immediately upon confirming an issue as eligible, as the first action of the run; issues carrying it are never re-picked and no stage runs on them. `orchestrator.roles.in_progress` in config names this same label.
- **Escalation label** — `orchestrator.roles.escalation`; applied only when a looped stage reaches `max_iterations`. Config-driven like stage labels.
- **Unblock labels** — `orchestrator.blocked_guard.unblock_labels` lists labels on a BLOCKER that mean "agent work is done" (see `Blocked-Issue Guardrail`).

- **Do not infer stage state from side signals.** Existing branches, commits on those branches, or open PRs are NOT the source of truth. An issue's label alone decides what happens next — even if a branch already contains commits for that issue, or an open PR exists. Never halt or escalate based on "the work looks already done"; trust the label.
- Transitions come only from the label's `transitions` entries in config (or `global_transitions`), never from ad-hoc reasoning about repo state.

## Invocation

1. Read `config.yaml` from the skill's directory (`skills/issue-orchestrator/config.yaml` relative to the skill root).
2. Query GitHub for issues matching any label in the `labels` section of config.
3. Select one issue at random (stateless: no bias toward any issue).
4. **Guard rail:** Skip the issue if it carries the `in-progress` label. This prevents picking up issues that are already being processed (e.g., if the orchestrator crashed mid-run).
5. **Guard rail (blocked):** Skip the issue if it is blocked by any OPEN issue — run BOTH dependency checks, every time, in order: native GitHub "blocked by" edges, then the body-text `Blocked by:` line (an empty native result does NOT skip the body check — see `Blocked-Issue Guardrail`). Before checking, auto-unblock: drop any native "blocked by" edge whose blocker carries a label from `orchestrator.blocked_guard.unblock_labels` (by default `ready-for-human`). For each done-but-unmerged blocker (native or body-text), resolve its dependency base branch before branch setup (see `Blocked-Issue Guardrail`, step 4). Never add `in-progress` to a blocked issue; move to the next candidate.
6. **Label immediately:** Once the issue is confirmed eligible (steps 3–5), add the `in-progress` label as the FIRST action — before branch setup, before reading the loop counter comments, and before running any skill. No other work happens on an unmarked issue, so a crash at any later step can never cause a double pickup. If adding the label fails (permissions, API error), abort this run without processing the issue and report the failure. **This label pins the run:** from this moment until step 10's reconciliation, the selected issue number is the single run identity. Every subsequent decision — which skill runs, which loop comments are read and written, which label is replaced, what the report says — is about that one number. Never switch the working issue mid-run; if evidence contradicts the selected issue (wrong labels, mismatched loop comment, work belonging to another issue), stop and apply `Crash & Stale-State Recovery`.
7. **Branch setup:** If an integration branch was provided at invocation (e.g., `--integration_branch=feature/int_upgrade`, optionally with `--base_branch=main`), **always use the provided branch as-is** — it overrides the `feature/issue-<n>` pattern, even if the branch already exists or diverges from the naming convention. Otherwise, generate the branch name from `config.yaml` (`feature/issue-<n>`) and create/checkout it. If the issue has a dependency base branch (see `Blocked-Issue Guardrail`, step 4) — and no integration branch was provided at invocation — create it from that branch instead of `branch.base`, and pass it as `base_branch` so every PR and diff in this run targets the dependency's branch. **Substitution is mandatory:** `<n>` is a placeholder — replace it with the actual issue number before any git command or skill handoff (issue 42 → `feature/issue-42`). The literal string `feature/issue-<n>` (or anything containing `<` or `>`) must never reach a git command, a label, a comment, or a skill. Never commit to `main`, `master`, `develop`, or `trunk`.
8. Run the configured skill for that issue's label — exactly the skill named in that label's config entry, for no other label — passing the issue number and branch info as context. Never run a skill mapped to a different label, and never let work from a previous session or another issue (e.g., findings quoted in context) substitute for the selected issue's stage. **Execute the stage skill in a subagent** (a child session with fresh context): the orchestrator's own conversation history — prior runs, other issues, accumulated reports — is NOT part of the subagent's context. Pass the subagent only the minimal package below. The stage's result is whatever the subagent's final report contains (see `Subagent Execution and Result Reporting`).
9. Based on the skill's outcome, **replace** the stage label: apply the appropriate transition label (see `transitions` in config) and **remove the stage label that triggered the run** (`gh issue edit <number> --remove-label <stage-label>`). The issue must never carry both a consumed stage label and its successor. Also remove the `in-progress` label — the run is ending, so the pickup guard no longer applies.
10. **Reconcile, then report:** before writing the report, verify the issue's final state matches the run's intended transition (re-read labels and the latest loop counter comment; see `Crash & Stale-State Recovery` if they don't). Fix any mismatch, then report results and exit. **Reconciliation never writes to the issue body** — only labels and a new failure comment (when the run failed and a comment is warranted).

## Branch Guardrail

**NEVER commit to `main`, `master`, `develop`, or `trunk`.** Every skill invocation must work on an integration branch.

```yaml
branch:
  base: "main"
  integration: "feature/issue-<n>"
  forbidden: ["main", "master", "trunk", "develop"]
```

- `base` — the target branch all work is compared against (default: `main`). Can be overridden at invocation via `--base_branch=<name>`.
- `branch` — the integration branch name. The config value is a *pattern* (`feature/issue-<n>`); `<n>` must be replaced with the issue number before the name is resolved or passed to a skill — a skill always receives the concrete name (`feature/issue-42`), never the literal pattern. **Overridden at invocation via `--integration_branch=<name>`:** when a branch name is provided, always use it verbatim — check it out if it exists (create from `base` if it does not), and never reject it because it doesn't match the `feature/issue-<n>` pattern.
- `forbidden` — branch names the orchestrator must refuse to commit to.

## Blocked-Issue Guardrail

**Never start an issue that is blocked by an OPEN issue.** A trigger label alone does not make an issue eligible: an issue can carry a pickup label while still being blocked by open work. Dependencies are declared in TWO places — native GitHub "blocked by" edges AND a `Blocked by:` line in the issue body — and **BOTH checks are MANDATORY on every run, in order: an empty native `blockedBy` NEVER ends the dependency check.** Repos and tickets are inconsistent: one ticket may declare its dependency natively while the next declares it only in body text. First normalize stale edges, then run steps 2 and 3 unconditionally; if either indicates blocked, skip the issue:

1. **Auto-unblock done blockers.** `orchestrator.blocked_guard.unblock_labels` lists labels on a blocker that mean "agent work is done" (by default, the `done` role label: its pipeline finished and it awaits a human merge — the agent side is done, so it must not hold its dependents hostage). For each native "blocked by" edge on the candidate issue, check the blocker's labels; if the blocker carries any unblock label, remove the edge:

   ```bash
   gh issue edit <n> --remove-blocked-by <blocker-number>
   ```

   A blocker carrying an unblock label counts as done regardless of whether its issue is still `OPEN` (open-with-label is the normal state at this stage). Removal is idempotent: if the edge is already gone, proceed.

2. **Native GitHub dependencies (authoritative):**

   ```bash
   gh issue view <n> --json blockedBy
   ```

   Skip if ANY node in `blockedBy.nodes` has `"state": "OPEN"`. Native edges are the source of truth for EDGES — but an empty result here does NOT mean "no dependencies": proceed to step 3, always.

3. **Body-text check (MANDATORY — runs even when step 2 returned no blockers).** Parse the `**Blocked by:**` line/section from the issue body, resolve each referenced issue (`#N`, full URL), and check its state and labels:

   ```bash
   gh issue view <ref> --repo <owner>/<repo> --json state,labels
   ```

   Skip if ANY referenced blocker is `OPEN` and carries none of the `orchestrator.blocked_guard.unblock_labels` labels. A referenced blocker carrying an unblock label (e.g., `ready-for-human`) passes this check and feeds its branch into step 4 — a body-text dependency with an OPEN PR gets its integration branch as the dependent's base exactly like a native one. There is no "native wins, skip body" shortcut: if BOTH signals name the same blocker, that is fine — do not double-penalize the issue (one blocker, one verdict), but NEVER skip the body check itself. An empty native `blockedBy` with a populated `Blocked by:` body line means the dependency check is NOT done. Only native edges are removed in step 1; the body is left untouched.

4. **Dependency base branch.** Every dependency that let this issue proceed — a native blocker auto-unblocked in step 1, or a body-text blocker that passed the step-3 check because it carries an unblock label — carries an unblock label by definition: its agent pipeline finished (`ready-for-human`) but a human has not merged its work yet. A dependent that starts now must build ON the dependency's code, so the dependency's branch OVERRIDES the base: its integration branch becomes the dependent's `base_branch`, the dependent's branch starts from it, and its PR must target it — NOT `branch.base`:

   For each such unblocked blocker (native OR body-text — a resolved issue number is a resolved issue number), resolve its branch name from the orchestrator's branch pattern (`branch.integration` with the blocker's issue number substituted; for a blocker whose work ran on an explicitly provided integration branch, the invocation-time name — when unknown, the pattern-derived name is the default). Then check the PR state for that branch:

   ```bash
   gh pr list --head feature/issue-<blocker-n> --state all --json number,state
   ```

   - **Open PR:** the dependency's work exists only on its integration branch. Set `base_branch` to the blocker's integration branch — create the dependent's branch from it (`git checkout -b feature/issue-<n> feature/issue-<blocker-n>`, fetching it from origin if needed), and the PR the pipeline creates MUST target it: `gh pr create --base feature/issue-<blocker-n> --head feature/issue-<n>`. Diffs (`git diff <base_branch>...<branch>`) then scope to the dependency's code — which is exactly what the check stages should review. This holds even when no native edge exists: a body-text `Blocked by: #N` line naming a ready-for-human dependency contributes its branch here exactly like a native edge does.
   - **Merged PR:** the dependency's work is already on `branch.base` — nothing special; proceed with the normal base.
   - **No PR at all, or only closed-without-merge PRs:** the blocker is marked done but its work exists nowhere concrete — unresolvable to a base branch. Treat it as blocking-in-practice: skip the issue and report it ("blocker #<n> is marked done but has no PR to stack on") rather than guessing a base.

   If there are multiple such unmerged unblock blockers, each of their branches must be integrated (merge/cherry-pick) before the dependent's branch is created, so its PR base contains ALL of the dependency work; when in doubt, pick the deepest (latest-updated) unmerged blocker branch as the base and note the others in the run report for a human to reconcile at merge time.

   Rules and boundaries:
   - **All blockers that passed the guard rail** participate — native (auto-unblocked in step 1) and body-text alike. A blocker still OPEN without an unblock label never reaches this step (steps 2–3 skipped the issue).
   - An **explicit `--base_branch`** at invocation overrides dependency bases; an explicit `--integration_branch` is used verbatim (its base is whatever was provided or `branch.base`). Dependency bases apply only on the default path.
   - When `orchestrator.blocked_guard.dependency_base.enabled` is `false`, skip this step entirely — auto-unblock still removes the edges, but dependents branch and PR against `branch.base` as before.

A blocked issue is left untouched: no `in-progress` label, no branch, no comment. Move to the next candidate issue from the same query. If every eligible issue is blocked or in-progress, report `"No unblocked issues to pick up"` and exit.

Every skill invocation receives:
- `issue` — the issue number (e.g., `42`)
- `branch` — the integration branch name (e.g., `feature/issue-42`)
- `base_branch` — the base branch: the dependency's integration branch when the issue had done-but-unmerged dependency blockers, native or body-text (see `Blocked-Issue Guardrail`, step 4); otherwise `branch.base` (e.g., `main`)

**The `branch` value handed to a skill must be the resolved, concrete branch name — the exact string checked out in git.** The orchestrator's config describes `feature/issue-<n>` as a *pattern*; `<n>` is substituted with the issue number (`feature/issue-42`), and it is the substituted result that gets passed. Handing a skill the pattern itself is a bug: verify before invoking that `branch` contains no `<` or `>` characters and that `git branch --show-current` (or `git rev-parse --verify`) confirms the same name exists locally. If the branch doesn't exist under that exact name, create it from the resolved `base_branch` first — never pass an unexpanded pattern.

Skills use this to:
- Create PRs against `base_branch`
- Comment on the correct PR (`gh pr comment <pr-number>`)
- Manage labels on the correct issue (`gh issue edit <number>`)
- Compare diffs against `base_branch` (`git diff main...feature/issue-42`)

## Config Structure

Each label in `config.yaml` is a first-class entry:

```yaml
labels:
  ready-for-hunt-bugs:
    skill: hunt-bugs
    transitions:
      - label: ready-for-hardening
        condition: success
      - label: failed-hunt-bugs
        condition: failure
    loop:
      max_iterations: 3
      tracked: true
```

- **`skill`** — which skill to run for this label.
- **`transitions`** — list of possible next labels and their conditions. Each entry has:
  - `label` — the target label to set.
  - `condition` — `success` or `failure`.
  - `when` (optional) — `loop_max_reached` means this transition only applies when the loop limit is exceeded.
- **`loop`** (optional) — only present on labels that can loop back. Contains:
  - `max_iterations` — max number of times this stage can be re-attempted (falls back to `orchestrator.max_loop_iterations`).
  - `tracked` — whether loop depth is tracked via issue comments (always `true`).
  - `on_max_reached` (optional) — the escalation label to apply when `loop >= max_iterations`; falls back to `orchestrator.roles.escalation`.
- **`count_stale_stage_failure`** (optional, default `false`) — set on a stage that has a `failure` transition into a loop-carrying `failed-*` fallback (e.g., `ready-for-spec-review` → `failed-spec-review`). When `true`, a FAILURE of this stage counts against the fallback's retry budget: the counter in the newest `LOOP TRACKING` comment is incremented (a new comment is posted) before the failure transition applies, and the incremented counter survives the bounce into the fallback and the fallback's success back into this stage. The counter clears only when this stage itself succeeds (the cycle resolves) or escalation fires. This prevents a ping-pong pipeline — where the fallback keeps succeeding and resetting the counter — from re-attempting the same underlying failure indefinitely. See `Loop Tracking` for the full semantics and worked example.

The escalation label is **loop-limit-only**: it is applied exclusively when a looped stage reaches `max_iterations`. A skill failure that has not exhausted the loop never triggers it — the stage's `failure` transition (or a loop increment and retry) applies instead.

The `labels` keys are the complete set of stage names the orchestrator knows. There is no built-in list of stages in the skill: a stage exists if and only if it has an entry here. Labels referenced only in `transitions`, `global_transitions`, or `orchestrator.roles` (e.g., terminal states with `transitions: []`) are configured without running a skill.

## Context Passed to Skills

Before invoking a skill, the orchestrator sets up the context:

1. **Resolve the integration branch.** If one was provided at invocation, use it verbatim (checkout existing, or create from `branch.base`). Otherwise substitute `<n>` in `branch.integration` with the issue number to generate it (e.g., `feature/issue-42`, not the literal pattern). This is the only place the branch name is formed; every later step reuses this exact resolved string.
2. **Create the branch** from `base_branch` (e.g., `git checkout -b feature/issue-42 main`) — which is the dependency's integration branch when `Blocked-Issue Guardrail` step 4 resolved one, otherwise `branch.base` (e.g., `main`).
3. **Pass to the skill** via environment variables or agent context — the resolved values only:
   ```yaml
   issue: 42
   branch: feature/issue-42
   base_branch: main        # or the dependency's branch, e.g. feature/issue-41
   ```
   Never pass the raw `feature/issue-<n>` pattern, and never wrap these in quotes or backticks inside commands that a skill will parse — the skill receives and uses the string as-is.

Every skill uses this context to:
- Create PRs: `gh pr create --base <base_branch> --head feature/issue-42` — the PR MUST target the `base_branch` received, never an inferred base: when the issue stacked on a dependency (see `Blocked-Issue Guardrail`, step 4), that is the dependency's integration branch, not `main`
- Comment on PRs: `gh pr comment <pr-number> --body "..."`
- Manage labels: `gh issue edit 42 --add-label <next stage label from config> --remove-label <current stage label>`
- Compare diffs: `git diff main...feature/issue-42`

## Subagent Execution and Result Reporting

**Every stage skill runs in a subagent** — a child session with fresh, isolated context. The orchestrator's conversation is never propagated to the subagent; only the task package below is. This keeps the subagent's context small and focused on the stage it must run, and keeps the orchestrator's context free of the subagent's working chatter.

### The task package (what the subagent receives)

Exactly these inputs, nothing else:

- `issue` — the issue number
- `branch` / `base_branch` — the resolved branch names
- The skill to run — the stage's `skill` value from config (the subagent loads that skill itself)
- A one-line instruction: run the skill to completion and end with the result marker (below)

Never include: the orchestrator's prior runs, other issues' findings, accumulated reports, or any context the subagent does not need for THIS stage. Loop-failure history is available to the subagent via the issue's comments (`gh issue view <number> --json comments`) if the stage's skill wants it; the orchestrator itself reads comments, never the body, for loop tracking.

### The result marker (how the orchestrator learns the outcome)

The subagent MUST end its final report with a single machine-readable line:

```
STAGE_RESULT: success | failure — <one-line reason>
```

- `success` — the stage's skill completed its work (e.g., review passed, implement committed and PR created).
- `failure` — the stage's skill ran but the work failed its check (e.g., review found blocking issues, tests failed).

The marker is the ONLY channel the orchestrator uses to decide the transition: it maps `success`/`failure` to the current label's `transitions` entries in config, exactly as it would for an in-process skill run. The subagent's full report may add detail (findings, PR link, what changed) — useful for the run report — but never overrides or supplements the marker's condition.

**Missing or ambiguous marker:** if the subagent's final report contains no `STAGE_RESULT:` line, or more than one, do NOT guess. Treat it as a crash: apply `Crash & Stale-State Recovery` rule 1 (release the `in-progress` claim, leave the issue at its stage label for the next run) and log the malformed report. A stage outcome is only ever established by an explicit marker.

**Subagent lifecycle:** the subagent runs in the background and reports when it goes idle. Wait for its report before reconciling (Invocation step 10) — the orchestrator never transitions an issue based on a subagent that has not reported, and never starts a second subagent for the same issue while one is running.

## Loop Tracking

Loop depth is tracked via **issue comments** — one comment per failed loop event. The orchestrator **reads the issue's comments** to determine how many times the current stage has been attempted. The issue body is NEVER touched (see `Issue Body Is Off-Limits`).

### Comment Format

The orchestrator posts a comment ONLY when a loop event occurs — a stage FAILURE that increments (or is about to exhaust) a retry budget. A plain stage transition (success OR failure-with-transition) is a label change and is NEVER commented. Example (label and escalation values come from config; shown here with the default config):

```
LOOP TRACKING
stage: ready-for-hunt-bugs
loop: 2
started: 2026-11-24T10:30:00Z
on_max_reached: for-human-review
```

Post it with:

```bash
gh issue comment <number> --body "LOOP TRACKING
stage: ready-for-hunt-bugs
loop: 2
started: 2026-11-24T10:30:00Z
on_max_reached: for-human-review"
```

Fields:
- `stage` — the label the counted failure belongs to (a key from the config's `labels` section) — the stage whose budget the counter is being written against.
- `loop` — consecutive failure count for that stage (starts at 0, increments on each failure of the SAME label; never carried into another stage). Exception: while a `count_stale_stage_failure` cycle is active, `loop` holds that cycle's counted-failure total and survives bounces between the flagged stage and its fallback until the cycle resolves (see `Loop Tracking` below).
- `started` — timestamp when the first attempt of the current counting cycle began.
- `on_max_reached` — the escalation label to apply when `loop >= max_iterations` (from the stage's `loop.on_max_reached`, or `orchestrator.roles.escalation`).

### Reading the Counter

To find the current count, read the issue's comments and take the MOST RECENT comment containing a `LOOP TRACKING` block:

```bash
gh issue view <number> --json comments
```

Rules:
- The newest `LOOP TRACKING` comment is the live counter; older ones are history.
- If no `LOOP TRACKING` comment exists, the counter is 0 — do NOT post a seed comment; comments are written only on failure events.
- If the newest comment's `stage` disagrees with the issue's current stage label (and it is not one of the two stages of an active `count_stale_stage_failure` cycle), the comment is stale — ignore it and treat the counter as 0 (`Crash & Stale-State Recovery` rule 3).

### Loop semantics (no inference needed)
- `loop` counts **consecutive failures of the CURRENT stage label** — the one carrying a `loop` entry in config. Stages without a `loop` entry never track a counter, with one exception: a stage whose config sets `count_stale_stage_failure: true` counts its failures against its fallback's budget (see the next bullet and `Loop Tracking`).
- **Failure of a loop-tracked stage:** increment `loop` by 1 and compare against that stage's `max_iterations`:
  - If the stage's config has a `failure` transition, apply it; the successor stage starts fresh (`loop: 0`).
  - If it has NO `failure` transition (typical for the `failed-*` fallback stages), the issue **keeps its current label** — the next run retries the same stage with the incremented count. This is the retry mechanism: no label churn, no reset.
- **Counted failure (`count_stale_stage_failure: true` on the current label):** increment the counter by 1 and compare against the `loop.max_iterations` of the target of the current label's `failure` transition (the `failed-*` fallback that carries the budget):
  - If `loop >= max_iterations` → apply the escalation (the counter comment's `on_max_reached`, or `orchestrator.roles.escalation`) INSTEAD of the failure transition; the ping-pong stops here.
  - Otherwise → apply the `failure` transition as usual, posting a comment with the new `stage`, the INCREMENTED `loop` (not reset), and the unchanged `started`. The fallback's `success` transition back into the flagged stage then PRESERVES that `loop` (the normal reset-on-success applies to every other successor) — the counted failure survives the bounce. The counter clears only when the flagged stage succeeds and leaves the cycle (`loop: 0`) or escalation fires.
- **Success** of any stage: apply the `success` transition; the successor stage starts fresh — the counter resets by absence (no comment is written; the next failure of the successor writes a fresh counter at 1). The counter is never carried into a different stage — except when the successor is a stage flagged `count_stale_stage_failure: true` (the cycle bounces back into the check stage), where `loop` is preserved so counted failures accumulate across bounces (see above).
- When `loop >= max_iterations`, the stage's `loop.on_max_reached` (or `orchestrator.roles.escalation`) applies and the stage stops retrying.
- **The counter is keyed to the stage, never to the run:** it resets only when the stage changes via a configured transition or succeeds. Re-running the same label (a retry) never resets it.
- The successor label is ALWAYS the `label` of the transition entry whose `condition` fired — look it up in config, never guess or infer from pipeline history. `config.yaml` is the single source of truth for routing: the worked examples elsewhere in this document are illustrative only and never define a transition target. Before applying any transition, verify with `gh issue view <number> --json labels` that the label you are about to add is the one named in the fired transition's config entry.
- The counter comment belongs to exactly one issue. Read comments only on the selected issue; if the newest comment's `stage` disagrees with the issue's current stage label, the comment is stale — ignore it (treat the counter as 0); see `Crash & Stale-State Recovery` rule 3.

### How the Orchestrator Interprets Loop Config

When the orchestrator finds an issue with a label that has `loop.max_iterations` in config:

1. **Read the issue's comments** using `gh issue view <number> --json comments`.
2. **Find the newest comment containing a `LOOP TRACKING` block** and parse its `stage`, `loop`, `started`, and `on_max_reached` fields.
3. **If no comment exists** — the counter is 0. Do NOT post a seed comment; a comment is written only when a failure occurs.
4. **If a comment exists but its `stage` disagrees with the current label** (and it is not an active `count_stale_stage_failure` cycle) — the comment is stale: ignore it, counter is 0.
5. **Run the skill** for the current label.
6. **On skill outcome:**
   - **Success** → apply the `success` transition label, **remove the stage label that triggered the run** (the issue must not carry both the consumed stage label and its successor), and post NO comment. Exception: if this run's `success` transition target is a stage flagged `count_stale_stage_failure: true` (the cycle is mid-bounce back into the check stage), PRESERVE the existing counter (the next counted failure of the check stage reads the newest `LOOP TRACKING` comment and continues from it) instead of letting it reset.
   - **Failure:**
     - If the CURRENT label carries a `loop` entry, increment `loop` by 1 and check if `loop >= max_iterations` (use the CURRENT label's `loop.max_iterations`):
       - If the stage's config has a `failure` transition and the limit is **not exceeded** → apply the `failure` transition label, **remove the stage label that triggered the run**, and post NO comment (fresh stage, fresh counter — resets by absence).
       - If the stage has **no `failure` transition** and the limit is not exceeded → **keep the current label** (remove only `in-progress`) and POST a new `LOOP TRACKING` comment with the incremented `loop`, the unchanged `started`, and this stage's `on_max_reached`; the next run retries this same stage.
       - If **exceeded** → apply the escalation transition (the stage's `loop.on_max_reached` label, or `orchestrator.roles.escalation`), **remove the stage label that triggered the run**, and POST a new `LOOP TRACKING` comment recording the exhausted count (`loop` at `max_iterations`, escalation label) so the audit trail shows why the issue was escalated.
     - Else if the CURRENT label's config sets `count_stale_stage_failure: true`: increment the counter by 1 and compare against the `loop.max_iterations` of the label named by this label's `failure` transition:
       - If **exceeded** → apply the escalation (`on_max_reached` from the counter comment, or `orchestrator.roles.escalation`) INSTEAD of the failure transition, **remove the stage label that triggered the run**, and POST a new `LOOP TRACKING` comment recording the exhausted count and the escalation.
       - If not exceeded → apply this label's `failure` transition, **remove the stage label that triggered the run**, and POST a new `LOOP TRACKING` comment with the new `stage` (the fallback), the INCREMENTED `loop` (not reset), and the unchanged `started`.
   - **No failure, no budget event → no comment.** Stage transitions are label changes only — never post transition comments.
7. **Never write to the issue body** — the only issue writes in this step are labels and, on the failure paths above, a NEW comment via `gh issue comment <number> --body "..."`.
8. **Remove the `in-progress` label** (the pickup guard must not survive the run; the new stage label — or terminal label — is the issue's state from here on).

### Example: A Looping Stage Flow

**This example is illustrative only — it does NOT define routing.** The transition targets below are whatever `config.yaml` said when the example was written, and the config changes over time. Every transition MUST be looked up in `config.yaml` at run time (see `Crash & Stale-State Recovery` rule 4: successors are never inferred, and a label in this document is never a transition target unless config says so).

Loop tracking lives on the `failed-*` fallback stages only (the stages that carry a `loop` entry with `on_max_reached`). A `failed-spec-review` run has no `failure` transition, so retries keep the same label and increment `loop` — each retry failure posts one `LOOP TRACKING` comment; the label churn itself is never commented:

```
Iteration 1: label=ready-for-spec-review → code-review fails → remove ready-for-spec-review, add failed-spec-review (no comment — plain transition)
Iteration 2: label=failed-spec-review, counter=0 → /implement fails → KEEP failed-spec-review, post comment {loop: 1}
Iteration 3: label=failed-spec-review, counter=1 → /implement fails → KEEP failed-spec-review, post comment {loop: 2}
Iteration 4: label=failed-spec-review, counter=2 → /implement fails → KEEP failed-spec-review, post comment {loop: 3} → 3 >= max_iterations → on_max_reached fires → remove failed-spec-review, add for-human-review, post comment {loop: 3, escalated} (terminal; no further retries)
```

Compare with a success that exits the retry loop — the counter resets by absence (the newest `LOOP TRACKING` comment no longer matches the new stage, so it is ignored):

```
label=failed-spec-review, counter=2 → /implement succeeds → remove failed-spec-review, add <successor of its success transition in config> (no comment)
```

### Example: The Ping-Pong Bypass and `count_stale_stage_failure`

A counter that resets on every stage change can be defeated by ping-pong: a check stage fails into its `failed-*` fallback, the fallback's skill succeeds, and the issue bounces back to the check stage with `loop: 0`. The same underlying failure then repeats forever without the budget ever climbing — `max_iterations` is never approached and `on_max_reached` never fires.

The fix is config-driven. The check stage carries `count_stale_stage_failure: true` (see `ready-for-hunt-bugs` and `ready-for-spec-review` in `config.yaml` — both check stages in the default pipeline are flagged). Two rules make the budget bite:

1. **Counted failure.** When a flagged stage FAILS, increment the counter by 1 and compare against the `loop.max_iterations` of the target of that stage's `failure` transition (the fallback that carries the budget). If the limit is exceeded → apply the escalation (`on_max_reached` from the counter comment, or `orchestrator.roles.escalation`) instead of the failure transition. Otherwise → apply the failure transition as usual, posting a `LOOP TRACKING` comment with the new `stage`, the INCREMENTED `loop` (not reset), and the unchanged `started`.
2. **The count survives the bounce.** When the fallback's `success` transition targets the flagged stage (the cycle mid-bounce — `failed-hunt-bugs` and `failed-spec-review` both succeed back into their check stage), the newest `LOOP TRACKING` comment's `loop` is PRESERVED (the flagged stage reads it on its next failure), not reset. The counter clears only when the flagged stage succeeds for real (its `success` transition leaves the cycle — the check passes) or escalation fires.

With the default config (`ready-for-spec-review` flagged, `failed-spec-review` budget `max_iterations: 3`; the same pairing exists for `ready-for-hunt-bugs` / `failed-hunt-bugs`), issue #23's timeline escalates on the third review failure instead of looping forever:

```
03:25  ready-for-spec-review → code-review FAILS → counted: loop 0→1 (< 3) → add failed-spec-review, post comment {stage: failed-spec-review, loop: 1}
03:42  failed-spec-review, counter=1 → implement SUCCEEDS → add ready-for-spec-review (no comment; loop PRESERVED at 1 — the fallback's success target is the flagged stage, the cycle is still active)
03:53  ready-for-spec-review, counter=1 → code-review FAILS → counted: loop 1→2 (< 3) → add failed-spec-review, post comment {stage: failed-spec-review, loop: 2}
04:13  failed-spec-review, counter=2 → implement SUCCEEDS → add ready-for-spec-review (no comment; loop preserved at 2)
04:25  ready-for-spec-review, counter=2 → code-review FAILS → counted: loop 2→3 → 3 >= max_iterations → on_max_reached fires → add for-human-review, post comment {loop: 3, escalated} (terminal)
```

The normal forward pipeline is unaffected: a flagged stage that SUCCEEDS leaves the cycle with a fresh counter (e.g., review passes → `ready-for-hardening`, no comment), and unflagged stages keep the plain reset-on-stage-change semantics. Any check stage in any pipeline can opt into the same budget by setting the flag — the mechanism is generic, the config decides where it applies.

## Label Management

All labels are defined in `config.yaml`, except the two fixed contract labels `ready-for-human` and `in-progress`, whose names are stable and may be referenced directly:

- **Stage (trigger) labels** — make an issue eligible for the orchestrator. These are exactly the keys of the config's `labels` section; any of them means "ready for orchestrator pickup," and the issue's label alone decides which stage runs.
- **`in-progress` (fixed contract)** — added immediately upon confirming an issue as eligible, before any other action (see Invocation step 6); prevents re-pickup of the same issue. No stage runs on it. Removed when the run ends (see the label replacement rule). Named by `orchestrator.roles.in_progress` in config.
- **Transition labels** — the target labels named in each stage's `transitions` (and `global_transitions`) entries.
- **Label replacement rule (fixed contract)** — transitions REPLACE, never accumulate. When a stage's run ends (success or failure), the orchestrator removes the stage label that triggered the run and the `in-progress` label, and adds only the transition target label. An issue must never carry a consumed stage label alongside its successor — a stale stage label makes an already-completed stage look eligible for pickup and can cause a stage to be re-run. Use `gh issue edit <number> --remove-label <label>` for each removal.
- **`ready-for-human` (fixed contract)** — the ONLY label that means human review is pending; it ends the agent pipeline. The orchestrator never runs pipeline stages on an issue carrying it. Named by `orchestrator.roles.done` in config.
- **Escalation label** (`orchestrator.roles.escalation`, default `for-human-review`) — marks escalation for human review. It is applied **only when a looped stage reaches `max_iterations`** (`loop >= max_iterations`); a plain skill failure never applies it.
- **Unblock labels** (`orchestrator.blocked_guard.unblock_labels`) — a native blocker carrying one of these labels is treated as done: its "blocked by" edge is removed so the dependent issue becomes eligible (see `Blocked-Issue Guardrail`).

Renaming a stage, adding a new stage, or changing any config-defined label requires editing `config.yaml` only — never the skill.

## Crash & Stale-State Recovery

A run may end early (crash, permission error, skill failure), leaving the tracker in an inconsistent state. Recover deterministically from observable state — never reconstruct intent by guessing what a previous session "meant," and never decide what happens next from a summary or checkpoint alone:

1. **Orphaned `in-progress` (a crash left the claim).** `in-progress` surviving a completed run is ambiguous: the run may have died before its transition. Re-read the issue's labels and the newest `LOOP TRACKING` comment. If the issue still carries its original stage label, the transition never applied: simply remove `in-progress` and leave the issue at its stage label for the next run. Do NOT transition based on work the dead session may have done — if that work exists, it gets re-done by the next proper run of the stage.
2. **Misrouted work.** If work addressed a different issue than the one carrying `in-progress` (e.g., findings from issue A were fixed while issue B was claimed), do NOT credit the work to either issue by inference. Release the claim on the mis-claimed issue (rule 1). The issue whose findings were actually fixed will re-enter its stage on a future run and the stage will either pass or re-apply the fixes — the label pipeline, not session memory, decides.
3. **Stale stage label + stale counter comment disagree.** The label is the source of truth (see `Labels Are the Source of Truth`). Act on the label; IGNORE any `LOOP TRACKING` comment whose `stage` disagrees with the label (treat the counter as 0) — never rewrite or delete comments, and never touch the issue body to "fix" a disagreement. Exception: if the comment's `stage` and the label are the two stages of an active `count_stale_stage_failure` cycle (the flagged stage paired with its `failure`-transition fallback), the comment is live — read its `loop` and continue the count.
4. **Successor labels are never inferred.** The successor of any stage is the `label` in that stage's `transitions` entry for the fired condition — read it from config every time. `config.yaml` is the single source of truth for routing; no example, comment, or worked flow elsewhere overrides it. If the config has no matching transition entry, that is a config error: log it, release the claim (rule 1), and stop. Never derive a successor from pipeline order, past sessions' plans, or checkpoint summaries.
5. **End-of-run reconciliation (mandatory).** Before reporting, re-read the issue: `gh issue view <number> --json labels`. The issue must carry exactly one state label — the transition target (or terminal label) — never the consumed stage label, and never `in-progress`. If anything differs, fix it now; the report must describe the state you verified, not the state you intended. Reconciliation never writes to the issue body.

## GitHub Operations

Uses `gh` CLI for all GitHub interactions:

- `gh issue list --label <trigger> --json number,title,body,labels` — find eligible issues
- `gh issue edit <number> --add-label <label>` — add labels
- `gh issue edit <number> --remove-label <label>` — remove labels
- `gh issue view <number> --json comments` — read the newest `LOOP TRACKING` comment (loop counter)
- `gh issue comment <number> --body "..."` — post a NEW `LOOP TRACKING` comment (failure/budget events only)
- `gh issue view <number> --json body` — READ ONLY for the blocked-issue guard rail's MANDATORY body-text check (runs every run, even when native `blockedBy` is empty); never write the body
- `gh issue view <number> --json blockedBy` — read native blocking dependencies (blocked-issue guard rail)
- `gh issue edit <number> --remove-blocked-by <blocker>` — drop a native edge whose blocker carries an `orchestrator.blocked_guard.unblock_labels` label (auto-unblock)
- `gh pr list --head <blocker-integration-branch> --state all --json number,state` — check whether a done-but-unmerged blocker's branch has an OPEN PR (dependency base branch, see `Blocked-Issue Guardrail`, step 4)

**Never use** `gh issue edit <number> --body <body>` or `--title` — the issue body and title are off-limits (see `Issue Body Is Off-Limits`).

## Report Format

On completion, report (values from config and the actual run):

```
Issue #42: "Implement feature X"
  Label: <current stage label>
  Skill: <skill run>
  Next label: <transition target>
  Loop depth: <n>
  Result: SUCCESS
  Branch: <integration branch>
  Base: <base_branch — the dependency's integration branch when stacked on an unmerged dependency, otherwise branch.base>
```

When the stage ran in a subagent (the default — see `Subagent Execution and Result Reporting`), include the subagent's one-line reason from its `STAGE_RESULT` marker in the report.

## Error Handling

- If no eligible issues exist: report "No issues to pick up" and exit.
- If every eligible issue is blocked: report "No unblocked issues to pick up" and exit. Never start a blocked issue, even if it carries a trigger label.
- If removing a native edge fails (permissions, blocker already unlinked): log the failure in the report and re-run the blocked check before deciding — do not silently treat the issue as unblocked.
- If a done-but-unmerged blocker (native or body-text) has no OPEN PR (no PR, or only closed-without-merge PRs): treat it as blocking-in-practice — skip the issue and report it ("blocker #<n> is marked done but has no PR to stack on"). Never guess a base branch and never fall back to `branch.base` for an unresolvable blocker.
- If the issue body is corrupted or missing: ignore it (the blocked-issue guard rail treats an absent `**Blocked by:**` line as no body blockers). NEVER write to the body to repair it; note the corruption in the run report for a human.
- If a `LOOP TRACKING` comment is malformed (missing fields): treat the counter as 0 and let the next failure write a fresh, well-formed comment. Never edit or delete comments.
- If `gh` is not available: report error and exit.
- If a stage skill is not found: log the failure in the report, restore the stage label (remove `in-progress`), and leave the issue in place for the next run — do NOT apply the escalation label. Escalation (`orchestrator.roles.escalation` / `for-human-review`) is reserved for loop-limit exhaustion only (see `Loop Tracking`).
- If a subagent's report lacks a valid `STAGE_RESULT:` marker (missing, duplicated, or ambiguous): treat it as a crash — release the `in-progress` claim, leave the issue at its stage label, and log the malformed report. Never infer the outcome from the subagent's prose.
- If a subagent fails to start (spawn error, permissions): log it in the report and exit without transitioning — the issue stays at its stage label for the next run.
- If a label removal fails during a transition (permissions, label already gone): retry once; if it still fails, log it in the report and remove the label on the next run before acting (a stale stage label must never be treated as fresh pickup — check the newest `LOOP TRACKING` comment's `stage` field to disambiguate).
- **Never resume or continue a previous session's run from its summary.** Each invocation starts a fresh run: query the tracker, select an issue, pin it (Invocation step 6), and derive every decision from live labels and config. A checkpoint summary is context, not state — if it disagrees with the tracker, the tracker wins (see `Crash & Stale-State Recovery`).
- **Retry loops are generic:** any label with a `loop` entry in config behaves the same — on failure the configured `failure` transition applies and `loop` increments; the orchestrator picks the label up again (its `skill` may restart the pipeline). Once `loop >= max_iterations`, the stage's `loop.on_max_reached` label (or `orchestrator.roles.escalation`) is applied and no further retries happen.
- **Ping-pong budgets are generic:** any stage with `count_stale_stage_failure: true` counts its failures against its `failure`-transition target's budget, and that count survives bounces until the cycle resolves. Config decides where it applies; the mechanism is the same everywhere.
