---
description: Varredura somente leitura do código atrás de defeitos de performance e backpressure, com relatório por gravidade
allowed-tools: Read Grep Glob Bash(git diff:*) Bash(git log:*)
argument-hint: <caminho, módulo ou diff a auditar>
---

Escopo: $ARGUMENTS

Isto é somente leitura. Não edite arquivos e não rode carga.

Aplique o checklist (seção 6) e o backpressure (seção 5) da skill lastro. Procure:

- Consulta N+1, consulta sem índice, lista sem paginação ou limite, campos não usados sendo buscados.
- Chamadas sem timeout (externas e de banco).
- Fila, pool e buffer sem limite; ausência de 429/503 na saturação.
- Retry em operação não idempotente; retry sem backoff, jitter ou limite; retry duplicado em camadas.
- Trabalho pesado dentro da requisição, cache sem invalidação ou TTL, conexão sem pool.
- I/O bloqueante em caminho assíncrono; log ou serialização excessivos e alocação em laço quente.
- Falta de id de correlação, de métricas de latência ou de saturação.

Se o escopo for grande, delegue ao agente `revisor-performance`, por área.

Relate por gravidade (alta, média, baixa). Para cada achado: `arquivo:linha`, o problema, o impacto provável e a correção sugerida. Não aplique correções.
