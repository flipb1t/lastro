# Load test template

Use only when the spec has a performance target or the human asks. Never run against production or a third-party API: point the app at stubs.

## k6 scenario

Save as `perf/scenario.js` and version it.

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 10 },   // warm-up (not evaluated)
    { duration: '3m', target: 50 },   // steady load
    { duration: '1m', target: 0 },    // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<300', 'p(99)<800'],  // ms, from the spec
    http_req_failed: ['rate<0.01'],                  // under 1% errors
  },
};

export default function () {
  const res = http.get(`${__ENV.BASE_URL}/api/items?limit=50`);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

## Run with limits

The application is limited. The load generator runs outside the limit, alone on its machine or container.

```bash
docker run --rm --cpus=1.5 --memory=3g -p 8080:8080 my-app:test
k6 run -e BASE_URL=http://localhost:8080 perf/scenario.js
```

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
