# Diagnosis Catalog

The full check list for Phase 2. Each check names: what to look for, the evidence that proves it, and the usual stack-level fix. Work the dimensions in order; a check with no evidence is a clean check, and clean checks are reported as such.

**All values are read from `config.yaml` at runtime.** No label name, skill name, branch name, or budget is hard-coded here. Where a check references "the config", it means the `config.yaml` resolved in Phase 1 of SKILL.md.

## D1. Pipeline Health

| Check | Evidence | Usual fix |
|-------|----------|-----------|
| Loop iterations consumed vs `max_iterations` | loop comment history, label events | Budget mis-tuned → adjust `loop.max_iterations` in config; or the check stage's skill is producing unfixable findings → see D6/D7 |
| Escalation fired (config `orchestrator.roles.escalation` label reached) | label event, loop comment | Identify WHICH stage exhausted its budget and why the fixes never landed; propose a skill-level fix, not just a bigger budget |
| Ping-pong cycle (check → fallback → check → fallback…) | alternating stage labels in label events where `count_stale_stage_failure` is not set on the check stage | Set the flag on the check stage's config entry |
| Attempts per stage | timeline grouped by stage label | A stage taking >2 attempts systematically → its skill's instructions are ambiguous; propose concrete prompt changes |
| Time per stage (createdAt deltas) | event timestamps | One stage dominating wall-clock → it is doing too much or retrying silently |
| Actual routing vs config transitions | compare label sequence with `config.yaml` | Divergence = orchestrator bug or stale config; quote both |

## D2. Commit Hygiene

| Check | Evidence | Usual fix |
|-------|----------|-----------|
| Fixup-on-fixup (same file/churn edited ≥2 times across attempts) | commit list, `git log --follow` per file | The earlier stage's finding was not actionable → sharpen the finding format in the producing skill (whichever skill config maps to that stage) |
| Revert commits | commit messages / diffs | A stage shipped work a later stage undid → conflict between them; escalate to D6 |
| Commits outside any configured stage | commit timestamps vs stage label windows | Orchestrator ran work no label authorized → config or SKILL.md gap |
| Scope creep (diff contains changes unrelated to the issue) | diff vs issue spec | The skill mapped to the implement stage is missing a scope rule → add one; or the ticket-producing skill produced an over-wide ticket |
| Churn ratio (total lines touched vs lines in final diff) | `gh pr view` additions/deletions vs re-edit counts | High churn + high loop count = findings cycle; correlate with D3 |

## D3. Review Outcomes

| Check | Evidence | Usual fix |
|-------|----------|-----------|
| Recurring finding themes across attempts | inline review comments grouped by theme | The same theme re-appearing means the skill mapped to the implement stage is not reading or cannot act on the first finding → make it load prior review findings explicitly |
| Flagged → "fixed" → re-flagged | same path/theme in consecutive review rounds | Fix-quality problem in the skill mapped to the implement or simplify stage; propose a "verify against the original finding" rule |
| Review verdict vs merged state | reviewDecision/mergedAt vs final diff | Merged despite CHANGES_REQUESTED → process/human issue, note in passing (stack-level: no enforcement gate exists — propose one only if the user wants it) |
| Reviews that found nothing after heavy churn | reviews with empty/near-empty bodies | A check stage passing without evidence → require the skill to state what it checked |

## D4. Issue Trajectory

| Check | Evidence | Usual fix |
|-------|----------|-----------|
| Backward label transitions (successor → earlier stage) beyond configured fallbacks | label events vs config transitions | Routing bug → fix config or orchestrator SKILL.md rule |
| Label churn volume (count of label add/removes) | issue events | Churn beyond pipeline size → stale-label cleanup missing; check the label replacement rule is followed |
| Body modified mid-flight (scope change) | issue edit history / comments quoting old body | Scope change without re-ticketing → propose a handoff rule between the ticket-producing skill and the implement-stage skill |
| Loop comment integrity (stage ≠ label, unexpected counter reset) | issue body vs label events | Orchestrator bug in `Crash & Stale-State Recovery`; quote the rule that was broken |
| Consumed stage label surviving next to successor | simultaneous labels in issue events | Label replacement rule violated → orchestrator fix |

## D5. Rule Violations

Check each rule the stack claims to enforce against observed behavior. Quote the rule, then the violation. All values come from config:

- **Branch guardrail** — commits on any branch listed in config `orchestrator.branch.forbidden`.
- **Unexpanded placeholders** — any label, branch, or commit containing literal `<n>` / `<` / `>`.
- **Pickup guard** — two concurrent runs on one issue (overlapping windows where the issue carries config `orchestrator.roles.in_progress`, duplicate work).
- **Label replacement** — consumed stage label + successor co-existing (both are keys in config `labels`).
- **Escalation discipline** — escalation label (config `orchestrator.roles.escalation`) applied without `loop >= max_iterations` for that stage.
- **Blocked guardrail** — work started on an issue blocked by an OPEN issue (issue events vs blockedBy history).
- **Subagent marker** — stage ended without a valid `STAGE_RESULT` line but the pipeline moved on anyway (inferable from label changes with no corresponding result comment).

## D6. Circular Conflicts

Two skills fight: each does what its own rules say, and the combination is broken. Look for:

- **Output/input contradiction** — skill A's required output violates skill B's required behavior. Example pattern: a hardening skill mandates structured logging and defensive error handling; a later cleanup skill strips comments/suppressions that make that handling legible. Evidence: a commit adding something a later commit removes, with both actions traceable to a skill's instruction (identify which skills by looking up config `labels.*.skill` for the stages that ran at those timestamps).
- **Bounce loop** — stage A fails into fallback, fallback re-runs the implement-stage skill, implement's output satisfies A's check but contradicts another stage's rule, which bounces it again. Evidence: alternating labels + the two rules quoted side by side.
- **Duplicate authority** — two skills claim binding authority over the same artifact (e.g., a review skill says findings are binding rulings and a later cleanup skill removes the comments recording them). Fix: one skill owns the artifact; the other defers, in writing.

For each circular conflict found, the fix is ALWAYS textual: change one skill's rule to carve out the exception, or add an explicit precedence statement ("when X and Y conflict, X wins because…"). Never propose removing a skill from the pipeline as the first remedy.

## D7. Rule Contradictions

Two rules that cannot both hold. Unlike D6 (behavioral conflict), this is a static contradiction in the rule text itself:

- Find pairs by searching the skills for shared vocabulary (label names, branch names, artifact names, "must"/"never" statements about the same object).
- Evidence of a live contradiction: the PR history shows one rule was violated in order to satisfy the other (e.g., a comment that had to stay for a hardening skill's requirements but a cleanup skill's rule says it must go — identify both skills via config `labels.*.skill`).
- Fix: amend one rule with an explicit exception or precedence clause; name both files in the recommendation.

## Severity Rubric

| Severity | Definition | Examples |
|----------|------------|----------|
| **Critical** | The lifecycle demonstrably wasted work or dead-ended | loop exhaustion → escalation; ping-pong cycle burning the budget; contradictory rules forced a violation; rework that reverted a prior stage's output |
| **Major** | One significant waste or rule violation | a check stage passed without checking; scope creep that required a mid-flight issue rewrite; fix-quality churn (flagged/fixed/re-flagged) |
| **Minor** | Hygiene drift, no measured cost yet | stray label; loop comment stage mismatch self-healed; commit message outside convention |

If a finding could be Critical or Minor depending on cost, use the timeline: count the wasted iterations/commits it caused and price it.