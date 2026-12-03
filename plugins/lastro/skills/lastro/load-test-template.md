# Load test template

Use only when the spec has a performance target or the human asks. Never run against production or a third-party API: point the app at stubs.

## k6 scenario

Save as `perf/scenario.js` and version it.

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

const BASE = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
  scenarios: {
    warmup: { executor: 'constant-vus', vus: 10, duration: '1m' },            // not evaluated
    steady: { executor: 'constant-vus', vus: 50, duration: '3m', startTime: '1m' },
  },
  thresholds: {
    'http_req_duration{scenario:steady}': ['p(95)<300', 'p(99)<800'],  // ms, from the spec
    'http_req_failed{scenario:steady}': ['rate<0.01'],                  // under 1% errors
  },
};

export default function () {
  const res = http.get(`${BASE}/api/items?limit=50`);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

## Run with limits

The application is limited. The load generator runs outside the limit, alone on its machine or container.

```bash
docker run --rm -d --cpus=1.5 --memory=3g --memory-swap=3g -p 8080:8080 my-app:test
k6 run -e BASE_URL=http://localhost:8080 perf/scenario.js
```

`--memory-swap` equal to `--memory` blocks extra swap (a real ceiling); `-d` frees the terminal for k6.

Use a database with realistic data volume. Repeat at least 3 rounds and compare the variance.

## Recording the result

Put this table in the PR or in `perf/RESULTS.md`:

| Item | Before | After |
|------|--------|-------|
| p95 (ms) | | |
| p99 (ms) | | |
| Throughput (req/s) | | |
| Error rate (%) | | |

- Machine (CPU, RAM, OS):
- Scenario (file and commit):
- App limits: 1.5 CPU, 3 GB
- Rounds: (N, with the spread between them)
- Verdict: within target / regression above tolerance (confirmed in a new round: yes/no)
