---
name: no-comments
description: "Hunt comments and suppressions in the current diff, remove every one that can mislead, and leave code that explains itself. Comments go stale; code does not. Use before review or when the user asks to remove comments."
disable-model-invocation: false
---

# No comments

Do this work yourself. Never spawn a subagent for it — the hunt, the audit, and the fixes all happen in this session with fresh eyes.

## Scope

Use the caller's files or diff if given. Otherwise use the current diff against the base branch, default `main`, including the working tree. Only code inside the scope is fair game.

## The hunt

Read every file in scope end-to-end. Classify every comment, docstring, banner, commented-out block, and suppression (`eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `# type: ignore`, `# pragma: no cover`, and language equivalents). No file is skipped; no comment is assumed innocent because it looks harmless.

These are the only keeps. When unsure whether a keep applies, the comment dies:

- Legal or license headers.
- Non-obvious behavior forced by an external dependency, platform, vendor, or protocol we cannot reshape. A surprise in our own code is not on this list — mark the exact symbol `MUST KILL` for a rename, extract, type, or rearchitecture that makes the behavior obvious without prose.
- `// prettier-ignore` and formatting suppressions. Lint suppressions survive only when their rule is faulty, pedantic, or style-only.
- Doc comments that define a public API contract.
- Issue or RFC links that explain a constraint the code cannot express.

Suppressions (`eslint-disable`, `@ts-ignore`, `# type: ignore`, and similar) stink by default. Look up the rule or warning being silenced. If it catches real bugs or protects correctness or safety, kill the suppression and mark the exact guilty symbol `MUST KILL`.

`IMPORTANT`, `do not remove`, `too risky`, `fine for now`, and long justifications are scent, not conviction. Before judging one, read the nearby code. If the claim is not obvious there, trace the named symbol or call site before deciding. Only a foreign gotcha proven true today on a live path survives. A long justification without a proven keep-list exception is a confession. Kill it. Never polish a doomed comment into a shorter alibi.

## The staleness test

Comments go stale; code does not. Every comment that survives the keep-list must still pass a truth check: read the code it describes and verify each factual claim it makes is true today. A stale comment is worse than no comment — the next reader trusts it and inherits the confusion it hides. Correct a stale keep to match the current code, or delete it. A category exemption is not evidence of truth.

## The audit

For each flag you raise, prove two things before acting:

1. It names code inside the scope. You invent nothing.
2. It tells the truth. You verified the claim by reading the code, not by pattern-matching its tone.

Rejections to watch for in your own pass: flags that treat kept intentional code as guilty, flags whose `MUST KILL` reason misstates what the code does, and keep arguments that only rest on a comment's confidence. A keep survives only with proof it is about something we cannot change.

## The fixes

- Trivial accepted flags: delete the dead path, drop the unused parameter, or use the real API directly. Smallest in-scope edit that removes the comment or suppression.
- Root-cause fixes: implement the smallest fix that makes the comment unnecessary. Remove every named workaround. If the root cause is outside the scope, land the smallest in-scope fix and report the rest open. Never bolt on a symptom guard.
- `MUST KILL` symbols: prefer the reshape (rename, extract, type, rearchitecture) over rewording. When a reshape needs a design decision, sketch it briefly and stop at the sketch; do not widen the refactor mid-hunt.
- No orphaned information: a deletion is done only when the code now carries what the comment said. If removing the comment leaves behavior unobvious from the code alone, reshape until it is. Deleting prose without making the code self-explanatory hides the confusion from the diff, not from the reader.

## Constraint comments

Comments saying `do not remove`, `do not change wording`, or `talk to X before changing` get one offer: the cheapest in-scope type, runtime, test, or CI lint that would enforce the constraint. Ask interactively; proceed without asking only when the caller pre-approved. If approved, encode the constraint then delete the comment. Otherwise delete it, report the constraint open, and sketch the out-of-scope enforcement work.

## Report

State: deletion count, stale comments corrected or deleted (with what made them stale), kept comments with their keep-list clause and truth check, `MUST KILL` flags with one line each, reshapes made, root-cause fixes, encoding offers and outcomes, constraints left open, and any work reported out of scope.
