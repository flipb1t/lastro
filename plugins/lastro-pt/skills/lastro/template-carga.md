# Modelo de teste de carga

Use só quando a spec tiver meta de performance ou o humano pedir. Nunca rode contra produção nem contra API de terceiro: aponte a aplicação para stubs.

## Cenário k6

Salve como `perf/scenario.js` e versione.

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

const BASE = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
  scenarios: {
    warmup: { executor: 'constant-vus', vus: 10, duration: '1m' },            // não avaliado
    steady: { executor: 'constant-vus', vus: 50, duration: '3m', startTime: '1m' },
  },
  thresholds: {
    'http_req_duration{scenario:steady}': ['p(95)<300', 'p(99)<800'],  // ms, vindos da spec
    'http_req_failed{scenario:steady}': ['rate<0.01'],                  // menos de 1% de erro
  },
};

export default function () {
  const res = http.get(`${BASE}/api/items?limit=50`);
  check(res, { 'status 200': (r) => r.status === 200 });
  sleep(1);
}
```

## Rodar com limites

A aplicação é limitada. O gerador de carga roda fora do limite, sozinho na máquina ou no contêiner.

```bash
docker run --rm -d --cpus=1.5 --memory=3g --memory-swap=3g -p 8080:8080 minha-app:teste
k6 run -e BASE_URL=http://localhost:8080 perf/scenario.js
```

`--memory-swap` igual a `--memory` impede swap extra (teto real); `-d` libera o terminal para o k6.

Use banco com volume de dados realista. Repita ao menos 3 rodadas e compare a variação.

## Registrar o resultado

Coloque esta tabela no PR ou em `perf/RESULTADOS.md`:

| Item | Antes | Depois |
|------|-------|--------|
| p95 (ms) | | |
| p99 (ms) | | |
| Vazão (req/s) | | |
| Taxa de erro (%) | | |

- Máquina (CPU, RAM, SO):
- Cenário (arquivo e commit):
- Limites da app: 1,5 CPU, 3 GB
- Rodadas: (N, com a variação entre elas)
- Veredito: dentro da meta / regressão acima da tolerância (confirmada em nova rodada: sim/não)
