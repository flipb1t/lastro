# Modelo de teste de carga

Use só quando a spec tiver meta de performance ou o humano pedir. Nunca rode contra produção nem contra API de terceiro: aponte a aplicação para stubs.

## Cenário k6

Salve como `perf/scenario.js` e versione.

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 10 },   // aquecimento (não avaliado)
    { duration: '3m', target: 50 },   // carga estável
    { duration: '1m', target: 0 },    // descida
  ],
  thresholds: {
    http_req_duration: ['p(95)<300', 'p(99)<800'],  // ms, vindos da spec
    http_req_failed: ['rate<0.01'],                  // menos de 1% de erro
  },
};

export default function () {
  const res = http.get(`${__ENV.BASE_URL}/api/items?limit=50`);
  check(res, { 'status 200': (r) => r.status === 200 });
  sleep(1);
}
```

## Rodar com limites

A aplicação é limitada. O gerador de carga roda fora do limite, sozinho na máquina ou no contêiner.

```bash
docker run --rm --cpus=1.5 --memory=3g -p 8080:8080 minha-app:teste
k6 run -e BASE_URL=http://localhost:8080 perf/scenario.js
```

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
