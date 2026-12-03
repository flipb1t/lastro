---
description: Build or run a load test with resource limits, compare with the spec targets and the previous round
argument-hint: <scenario, endpoint or spec path>
---

Target: $ARGUMENTS

Follow the lastro skill, section 3, and `load-test-template.md`.

1. Read the spec targets (p95/p99, throughput, error rate, regression tolerance). If there is no target and the human did not ask for a test, stop and say so.
2. Create or update the versioned scenario (k6 or Locust) with warm-up, percentile thresholds and the error-rate threshold.
3. Refuse to run against production or a third-party API (payment, e-mail, tax), even in a sandbox/staging environment. Check the base URL and the app configuration. Require stubs or mocks. Only an explicit order from the human overrides this.
4. Before running, show the human: the command, the target URL, the limits (app at 1.5 CPU and 3 GB, load generator outside and alone), the data volume and the duration. Ask for confirmation. Do not run without it.
5. After confirmation, run at least 3 rounds and look at the variance.
6. Compare with the targets and with the previous round. A regression counts only above the tolerance and when confirmed in a new round.
7. Report the before x after table, the machine, the scenario, the rounds and the verdict.
