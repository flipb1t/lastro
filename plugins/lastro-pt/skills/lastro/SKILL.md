---
name: lastro
description: Use ao projetar, revisar ou otimizar código com risco de performance: APIs, banco, filas, workers, integrações, metas de latência ou vazão, lentidão, carga, ou para o sistema rodar estável em máquinas modestas.
---

# lastro: performance e backpressure do sistema que você constrói

O lastro mantém o sistema estável sob carga e em máquinas modestas. Limitar CPU e memória faz o gargalo aparecer cedo e torna os números comparáveis entre máquinas.

## 1. Regra-mãe: medir antes de mexer

- Otimização prematura é proibida. Micro-otimização, cache, paralelismo ou reescrita só com medição que aponte o gargalo. Exceção: os defeitos do checklist (seção 6) se evitam desde o início.
- Profiler antes de palpite.
- Uma mudança por vez.
- Número antes x depois, na mesma máquina e no mesmo cenário.
- Ganho que não se mede não entra.
- Código simples e correto primeiro.

## 2. Metas na spec

Toda funcionalidade com risco de performance traz na spec: latência p95 e p99, vazão, taxa de erro e a tolerância de regressão (por exemplo, p95 pior em mais de 10%). Se não houver meta, registrar "sem meta de performance" na spec. Sem meta, não rodar teste de carga e não bloquear a entrega por performance.

## 3. Teste de carga como sensor

Só com meta na spec ou pedido do humano.

- Cenário reproduzível e versionado no repositório (k6, Locust). Veja `template-carga.md`.
- Metas em percentil (p95/p99), vazão e taxa de erro. Nunca usar média como meta.
- Regressão reprova só acima da tolerância da spec, na mesma máquina e cenário, e confirmada em nova rodada.
- Limitar a aplicação a 1,5 CPU e 3 GB: `docker run -d --cpus=1.5 --memory=3g --memory-swap=3g`. `--memory-swap` igual a `--memory` impede swap extra (teto real); `-d` libera o terminal para o k6. O gerador de carga roda fora do limite e sozinho.
- Dados com volume realista, senão índice faltando não aparece.
- Aquecer antes de medir. Repetir e olhar a variação.
- Soak (teste longo, para vazamento) só se pedido.
- NUNCA rodar contra produção nem contra API de terceiro (pagamento, e-mail, fiscal), mesmo em homologação. Usar stub ou mock. Exceção só com ordem explícita.

## 4. Linha de base e eliminação

1. Endpoint que devolve uma constante: mede o teto do framework e da infraestrutura.
2. Recolocar o código real bloco a bloco, medindo a cada passo.
3. O passo que derruba o número é o gargalo. Otimizar só ele e medir de novo.

O experimento fica em branch local descartável, nunca commitado nem em ambiente compartilhado. Reverter e registrar só os números.

## 5. Backpressure e controle de fluxo

- Fila, pool e buffer sempre com limite.
- Saturou: recusar explícito (429/503 com `Retry-After`) em vez de acumular memória e latência.
- Timeout em toda chamada externa e de banco.
- Retry só em operação idempotente, com backoff exponencial, jitter e limite de tentativas. Respeitar `Retry-After`. Retry em uma camada só.
- Circuit breaker, rate limit por cliente e degradação graciosa: quando a spec pedir ou a medição justificar.
- Dependência ou camada nova só com aprovação do humano.

## 6. Checklist dos padrões que mais custam

- Consulta N+1 e consulta sem índice (conferir o plano da consulta, por exemplo `EXPLAIN`).
- Lista sem paginação ou limite; buscar coluna ou campo que não usa.
- Payload e bundle grandes (comprimir, dividir, carregar sob demanda).
- Trabalho pesado dentro da requisição em vez de fila ou job.
- Cache sem regra de invalidação e TTL; conexão sem pool.
- I/O bloqueante em caminho assíncrono.
- Log ou serialização excessivos no caminho quente; alocação dentro de laço quente.

## 7. Observabilidade

- Log estruturado com id de correlação, sem dado sensível nem segredo. Trace entre serviços.
- Métricas de latência, vazão, erros e saturação (CPU, memória, fila, pool).
- Métrica em produção confirma o ganho medido e detecta regressão que o teste não pegou.
