---
description: Find the bottleneck of an endpoint or flow with a baseline and elimination, measuring before changing anything
argument-hint: <endpoint or flow to measure>
---

Target: $ARGUMENTS

Follow the lastro skill, sections 1 and 4. Measure before any change.

1. Confirm the target and the performance goal in the spec (p95/p99, throughput, error rate). If there is none, say so and ask the human whether to continue.
2. Set up the run with the limits from the skill (1.5 CPU, 3 GB for the app; load generator outside the limit). Never run against production or a third-party API, even in a sandbox/staging environment; use stubs. Before running, show the command, the target URL, the limits and the duration, and ask for confirmation. Do not run without it.
3. Baseline: measure a version of the endpoint that returns a constant. This is the ceiling of the framework and infrastructure.
4. Put the real code back piece by piece, measuring after each step. Do this in a throwaway local branch. Never commit it and never use a shared environment.
5. The step that drops the number is the bottleneck. Use a profiler to confirm the cause.
6. Report: table of steps with numbers, the bottleneck, the evidence, and a proposed single change. Do not apply it without the human's approval.
7. Revert the experiment branch. Keep only the numbers.
