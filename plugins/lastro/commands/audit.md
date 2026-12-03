---
description: Read-only scan of the code for performance and backpressure defects, with a report by severity
allowed-tools: Read Grep Glob Bash(git diff:*) Bash(git log:*)
argument-hint: <path, module or diff to audit>
---

Scope: $ARGUMENTS

This is read-only. Do not edit files and do not run load.

Apply the checklist (section 6) and backpressure (section 5) of the lastro skill. Look for:

- N+1 queries, queries without an index, lists without pagination or limit, unused fields fetched.
- Calls without a timeout (external and database).
- Queues, pools and buffers without a limit; no 429/503 on saturation.
- Retry on a non-idempotent operation; retry with no backoff, jitter or limit; retry duplicated across layers.
- Heavy work inside the request, cache without invalidation or TTL, connection without a pool.
- Blocking I/O in an async path; excessive logging or serialization and allocation in a hot loop.
- Missing correlation id, latency or saturation metrics.

If the scope is large, delegate to the `performance-reviewer` agent, by area.

Report by severity (high, medium, low). For each finding: `file:line`, the problem, the likely impact, and the suggested fix. Do not apply fixes.
