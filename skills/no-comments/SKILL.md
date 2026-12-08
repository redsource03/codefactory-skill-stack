---
name: no-comments
description: "Hunt comments and suppressions in the current diff, audit them against a strict keep-list, and remove everything that survives the audit. Use before review or when the user asks to remove comments."
disable-model-invocation: false
---

**Why we remove comments:** comments go stale; code does not. A stale comment is worse than no comment — the next reader trusts it and inherits the confusion it hides. Removal is aggressive because doubt is resolved by deletion: everything inside the scope is meat unless a keep-list clause proves otherwise.

## Scope

Use the caller's files or diff if given. Otherwise use the current diff against the base branch, default `main`, including the working tree. Only code inside the scope is fair game.

## The hunt

Read every file in scope end-to-end. Classify every comment, docstring, banner, commented-out block, and suppression (`eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `# type: ignore`, `# pragma: no cover`, and language equivalents). No file is skipped; no comment is assumed innocent because it looks harmless.

These are the only keeps. When unsure whether a keep applies, the comment dies:

- Legal or license headers.
- Non-obvious behavior forced by an external dependency, platform, vendor, or protocol we cannot reshape. A surprise in our own code is not on this list — mark the exact symbol `MUST KILL` for a rename, extract, type, or rearchitecture that makes the behavior obvious without prose.
- Functionally load-bearing comments: annotations a tool, framework, or runtime reads to work. Docstrings or decorators consumed by code generation or schema tooling (MCP tool definitions, Pydantic field descriptions, OpenAPI/GraphQL schemas, OpenTelemetry annotations), parser directives (`# type:` stubs, `pyright`/`mypy` config blocks, `#nosec`, `@SuppressWarnings`), and metadata frameworks that carry semantics in prose (Javadoc-style tags the compiler or generator reads). Deleting these breaks the build or behavior. Verify the consumer before keeping: read the tool's docs or source, not the comment. If the annotation is load-bearing but the prose inside it is stale, correct the prose — the load-bearing form stays.
- `// prettier-ignore` and formatting suppressions. Lint suppressions survive only when their rule is faulty, pedantic, or style-only.
- Doc comments that define a public API contract.
- Issue or RFC links that explain a constraint the code cannot express.

Suppressions (`eslint-disable`, `@ts-ignore`, `# type: ignore`, and similar) stink by default. Look up the rule or warning being silenced. If it catches real bugs or protects correctness or safety, kill the suppression and mark the exact guilty symbol `MUST KILL`.

`IMPORTANT`, `do not remove`, `too risky`, `fine for now`, and long justifications are scent, not conviction. Before judging one, read the nearby code. If the claim is not obvious there, trace the named symbol or call site before deciding. Only a foreign gotcha proven true today on a live path survives. A long justification without a proven keep-list exception is a confession. Kill it. Never polish a doomed comment into a shorter alibi.

## The audit

For each flag you raise, prove two things before acting:

1. It names code inside the scope. You invent nothing.
2. It tells the truth. You verified the claim by reading the code, not by pattern-matching its tone.

Rejections to watch for in your own pass: flags that treat kept intentional code as guilty, flags whose `MUST KILL` reason misstates what the code does, and keep arguments that only rest on a comment's confidence. A keep survives only with proof it is about something we cannot change.

## The fixes

- Trivial accepted flags: delete the dead path, drop the unused parameter, or use the real API directly. Smallest in-scope edit that removes the comment or suppression.
- Root-cause fixes: implement the smallest fix that makes the comment unnecessary. Remove every named workaround. If the root cause is outside the scope, land the smallest in-scope fix and report the rest open. Never bolt on a symptom guard.
- `MUST KILL` symbols: prefer the reshape (rename, extract, type, rearchitecture) over rewording. When a reshape needs a design decision, sketch it briefly and stop at the sketch; do not widen the refactor mid-hunt.

## Verify and ship

Removing comments must not change behavior. After every deletion batch, run the project's unit tests before moving on — not once at the end. If a test fails, the removal broke something: fix the cause (restore the comment with its keep-list clause, complete the reshape, or repair the regression the removal exposed) and re-run until the suite is green. Never paper over a failure by skipping, weakening, or deleting the test.

Only with the suite green: commit the changes and open the PR using the repository's `pr` skill. If no test suite exists, verify the changes another way (type-check, lint, build) and say so in the report.

## Constraint comments

Comments saying `do not remove`, `do not change wording`, or `talk to X before changing` get one offer: the cheapest in-scope type, runtime, test, or CI lint that would enforce the constraint. Ask interactively; proceed without asking only when the caller pre-approved. If approved, encode the constraint then delete the comment. Otherwise delete it, report the constraint open, and sketch the out-of-scope enforcement work.

## Report

State: deletion count, kept comments with their keep-list clause, `MUST KILL` flags with one line each, reshapes made, root-cause fixes, encoding offers and outcomes, constraints left open, test results (suite name, green status, any failures fixed and how), and any work reported out of scope.
