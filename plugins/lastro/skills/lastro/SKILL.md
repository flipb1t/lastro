---
name: lastro
description: Use when designing, reviewing or optimizing code with performance risk: APIs, databases, queues, workers, integrations, latency or throughput targets, slowness, load, or making the system run stable on modest machines.
---

# lastro: performance and backpressure of the system you build

lastro (ballast) keeps the system stable under load and on modest machines. Limiting CPU and memory makes the bottleneck show up early and makes numbers comparable across machines.

## 1. Master rule: measure before you touch

- Premature optimization is forbidden. No micro-optimization, cache, parallelism or rewrite without a measurement that points at the bottleneck. Exception: the defects in the checklist (section 6) are avoided from the start.
- Profiler before guesswork.
- One change at a time.
- Report numbers before x after, on the same machine and the same scenario.
- A gain that is not measured does not go in.
- Simple and correct code first.

## 2. Targets in the spec

Each feature with performance risk states in its spec: p95 and p99 latency, throughput, error rate, and the regression tolerance (for example, p95 worse by more than 10%). If there is no target, write "no performance target" in the spec. Without a target, do not run load tests and do not block delivery on performance.

## 3. Load test as a sensor

Run only when the spec has a target or the human asks.

- Scenario reproducible and versioned in the repository (k6, Locust). See `load-test-template.md`.
- Targets in percentiles (p95/p99), throughput and error rate. Never use the average as a target.
- A regression fails only above the spec tolerance, on the same machine and scenario, and confirmed in a new round.
- Limit the application to 1.5 CPU and 3 GB: `docker run -d --cpus=1.5 --memory=3g --memory-swap=3g`. `--memory-swap` equal to `--memory` blocks extra swap (a real ceiling); `-d` frees the terminal for k6. The load generator runs outside that limit and alone.
- Data with realistic volume, otherwise a missing index does not show up.
- Warm up before measuring. Repeat and look at the variance.
- Soak test (long run, for leaks) only if requested.
- NEVER run against production or against a third-party API (payment, e-mail, tax), even in a sandbox/staging environment. Use a stub or mock. Exception only with an explicit order.

## 4. Baseline and elimination

1. Endpoint that returns a constant: measures the ceiling of the framework and infrastructure.
2. Put the real code back piece by piece, measuring at each step.
3. The step that drops the number is the bottleneck. Optimize only it and measure again.

The experiment lives in a throwaway local branch, never committed and never in a shared environment. Revert it and record only the numbers.

## 5. Backpressure and flow control

- Queues, pools and buffers always have a limit.
- Saturated: refuse explicitly (429/503 with `Retry-After`) instead of piling up memory and latency.
- Timeout on every external call and every database call.
- Retry only idempotent operations, with exponential backoff, jitter and an attempt limit. Respect `Retry-After`. Retry in one layer only.
- Circuit breaker, per-client rate limit and graceful degradation: when the spec asks for it or the measurement justifies it.
- A new dependency or layer needs approval from the human.

## 6. Checklist of the costliest patterns

- N+1 queries and queries without an index (check the query plan, for example `EXPLAIN`).
- Lists without pagination or limit; fetching columns or fields that are not used.
- Large payloads and bundles (compress, split, load on demand).
- Heavy work inside the request instead of a queue or job.
- Cache without invalidation rule and TTL; connections without a pool.
- Blocking I/O in an asynchronous path.
- Excessive logging or serialization on the hot path; allocation inside a hot loop.

## 7. Observability

- Structured logs with a correlation id, with no sensitive data and no secrets. Trace across services.
- Metrics for latency, throughput, errors and saturation (CPU, memory, queue, pool).
- A production metric confirms the measured gain and detects regressions the test did not catch.
