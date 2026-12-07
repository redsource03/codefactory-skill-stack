---
name: resiliency
description: "Evaluate code changes for resilience, observability, and error handling. Apply logging, metrics, rate limiting, retries, and back-off strategies. Uses discover-scoped file change analysis."
disable-model-invocation: false
---

# Resiliency

Evaluate and harden code changes for resilience, observability, and error handling. This skill ensures code can handle failures gracefully, is observable in production, and implements production-grade patterns.

## Invocation

This skill is invoked by the issue-orchestrator after `hunt-bugs` completes. It receives:
- `issue` — the issue number (e.g., `42`)
- `branch` — the integration branch (e.g., `feature/issue-42`)
- `base_branch` — the base branch (e.g., `main`)

## Tool Efficiency (required)

Each shell call is a full model round-trip. Runs here have hit 130+ shell calls because the agent verified every assumption against installed library source, probed degenerate data shapes, and re-ran checks. Follow these rules:

1. **One diff load, not per-file.** Get the entire change set in a single command:
   ```bash
   git diff <base_branch>...<branch>          # full patch
   git diff <base_branch>...<branch> --stat   # file list (omit unless you need sizes)
   ```
   Never run `git diff` per file, and never re-run it after the first load — the diff is already in context.
2. **Read whole files, never slices.** Use the `read` tool (up to 2000 lines/page) instead of `sed -n`, `head`, `tail`, or `cat`. Use `grep`/`glob` tools for searching — never shell out to `grep`, `rg`, `find`, or `ls`.
3. **Limit library verification to changed-file assumptions.** When a change depends on a library's internals, read only the specific source files that pin those assumptions (via `read`/`grep` tools on the installed path) — in at most a few batched lookups. Do not walk the library's full source tree.
4. **Analyze, don't probe.** Reason about degenerate inputs, failure modes, and edge cases from the code itself. Only execute a simulation or probe when static analysis cannot answer the question AND the answer would change your findings.
5. **Batch independent commands.** When several commands are genuinely needed, put them in one shell invocation with `&&`.
6. **Verify once.** After all edits are complete, discover the test command once (check `package.json` scripts, `Makefile`, `pyproject.toml`) and run tests + linter exactly once. Do not re-run after every individual change.
7. **No exploratory probing.** Do not run commands to "check" things already visible in the diff or file contents.

## Process

### 1. Discover and Load All Changes

Single batched command (see Tool Efficiency rule 1):

```bash
git diff <base_branch>...<branch>
```

Only evaluate the changed files and their direct dependencies.

### 2. Evaluate Resilience

For each changed file, check:

- **Failure modes** — What happens if dependencies fail? (DB down, API timeout, network error, disk full)
- **Graceful degradation** — Does the code fail gracefully or crash?
- **Input validation** — Are external inputs validated? What about malformed data?
- **State consistency** — If a partial failure occurs, is the system in a consistent state?
- **Idempotency** — Can the operation be safely retried without side effects?
- **Resource exhaustion** — Can the code be triggered to exhaust memory, file handles, or connections?
- **Timeout handling** — Are external calls (DB, API, file system) properly timed out?
- **Backpressure** — Does the code handle backpressure (e.g., too many concurrent requests)?

### 3. Evaluate Observability

Check that the code is observable in production:

- **Structured logging** — Are logs structured (JSON) with consistent fields (timestamp, level, message, context)?
- **Log levels** — Appropriate use of `debug`, `info`, `warn`, `error`?
- **Correlation IDs** — Are request IDs propagated through the call chain?
- **Missing log points** — Are there critical paths with no logging?
- **Sensitive data** — Are passwords, tokens, PII excluded from logs?
- **Log completeness** — Do logs capture enough context to debug issues?

### 4. Evaluate Error Handling

- **Error boundaries** — Are errors caught at the right level? (Not too broad, not too narrow)
- **Error propagation** — Are errors propagated correctly (not swallowed)?
- **Custom error types** — Are domain-specific errors used (not generic `Error`)?
- **Retry logic** — Are transient errors retried with backoff?
- **Fallback values** — Are default/fallback values provided where appropriate?
- **User-facing errors** — Are user-facing errors friendly and actionable?
- **Stack traces** — Are stack traces captured for debugging (but not exposed to users)?

### 5. Apply Production Patterns

For each changed file, apply these patterns where missing:

#### Logging
```typescript
// Before
console.log("Processing request");

// After
logger.info("Processing request", { userId, requestId, timestamp: Date.now() });
```

#### Metrics
- Add counters for key operations (e.g., `requests_total`, `errors_total`)
- Add histograms for latency-sensitive operations
- Add gauges for resource usage
- Use the project's existing metrics library (e.g., Prometheus, OpenTelemetry)

#### Rate Limiting
- Are external API calls rate-limited?
- Are user-facing endpoints rate-limited?
- Is there a sliding window or token bucket implementation?
- Are rate limit headers returned to the client?

#### Retries with Back-off
- Implement exponential backoff with jitter for transient failures
- Use the project's existing retry library (e.g., `p-retry`, `retry-axios`)
- Set appropriate max retries (usually 3-5)
- Distinguish between retriable (network, timeout) and non-retriable (validation, auth) errors
- Add a circuit breaker for repeated failures

#### Timeout Configuration
- All external calls should have explicit timeouts
- Timeouts should be configurable (not hardcoded)
- Timeout errors should be categorized (e.g., `ConnectionTimeoutError`)

### 6. Verify

- All changed files are evaluated
- Missing patterns are applied
- No new observability gaps are introduced
- The code is production-ready
- **Run the project's test suite and linter exactly once**, batched in one shell call:

  ```bash
  # Discover the test command once (package.json "test" script, pytest, cargo test, Makefile, etc.), then:
  <test-command> && <lint-command>
  ```

  Example for a Python project: `pytest -q && ruff check .`
  Do not re-run the suite after each individual fix — batch your edits, then verify once. If tests fail, fix the regression and re-run only if the fix was substantive. Never weaken or delete tests to make them pass.

### 7. Document

Document only significant changes that affect understanding.

## Output

After evaluation and hardening, commit the changes to the integration branch (`branch`). Then signal `success` to the orchestrator so it transitions to `ready-for-spec-review`.

## Key Principle

You are the last technical checkpoint before human review. Your job is to ensure the code can handle the real world — failures, edge cases, and production conditions — not just the happy path. You never say "looks good" without actually evaluating resilience, observability, and error handling.
