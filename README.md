# lastro

[Português](README.pt-BR.md)

lastro (ballast) keeps the system you build stable under load and on modest machines. It is a Claude Code plugin about the performance and backpressure of the software the agent writes.

"Lastro" is Portuguese for ballast: the weight that keeps a boat stable in any sea.

## Why

Code can be correct and still fall over under load. Typical causes: optimizing by guesswork, queries without an index, lists without a limit, calls without a timeout, unbounded queues, retries that make an outage worse. lastro turns the fix for each into a short, checkable rule. Limiting CPU and memory makes the bottleneck show up early and makes numbers comparable across machines.

## The seven sections

1. **Master rule: measure before you touch.** No optimization without a measurement; profiler before guesswork; one change at a time; numbers before x after on the same machine and scenario.
2. **Targets in the spec.** p95/p99, throughput, error rate and regression tolerance, or an explicit "no performance target".
3. **Load test as a sensor.** Only with a target or on request. Versioned k6 or Locust scenario, percentile targets, app limited to 1.5 CPU and 3 GB, load generator outside the limit, realistic data, never against production or third-party APIs.
4. **Baseline and elimination.** Start from an endpoint that returns a constant, put the real code back piece by piece; the step that drops the number is the bottleneck.
5. **Backpressure and flow control.** Bounded queues, pools and buffers; 429/503 with `Retry-After` when saturated; timeouts everywhere; retries only when idempotent, with backoff and jitter, in one layer.
6. **Checklist of the costliest patterns.** N+1 and missing indexes, unbounded lists, large payloads, heavy work in requests, caches without TTL, no connection pool, blocking I/O, hot-path logging.
7. **Observability.** Structured logs with correlation id, traces, metrics for latency, throughput, errors and saturation.

## Commands

| Command | Purpose |
|---------|---------|
| `/lastro:measure <target>` | Baseline and elimination to find the bottleneck of an endpoint or flow |
| `/lastro:load <scenario>` | Build or run a load test with limits; compare with targets and the previous round. Refuses production and third-party APIs; asks for confirmation before running |
| `/lastro:audit <scope>` | Read-only scan with the checklist and backpressure rules; report by severity with `file:line` |

Agent: `performance-reviewer`, read-only, applies the checklist and backpressure rules to a diff or an area.

The Portuguese edition (`lastro-pt`) uses `/lastro-pt:medir`, `/lastro-pt:carga`, `/lastro-pt:auditar` and the agent `revisor-performance`.

## Install

```bash
claude plugin marketplace add flipb1t/lastro
claude plugin install lastro@lastro --scope project      # English
claude plugin install lastro-pt@lastro --scope project   # Portuguese (Brazil)
```

Install one edition, not both. Without `--scope`, the plugin installs for the user and applies to all projects. With `--scope project`, it is recorded in the project's `.claude/settings.json`.

## Example

```bash
/lastro:measure POST /orders
/lastro:load perf/scenario.js
/lastro:audit src/orders
```

## Companion: keel

How the agent works (workflow, gates, limits): https://github.com/flipb1t/keel

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). English and Portuguese editions must stay in parity: change both in the same PR.

## License

MIT. See [LICENSE](LICENSE).
