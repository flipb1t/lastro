---
description: Montar ou rodar teste de carga com limites de recurso, comparando com as metas da spec e com a rodada anterior
argument-hint: <cenário, endpoint ou caminho da spec>
---

Alvo: $ARGUMENTS

Siga a skill lastro, seção 3, e `template-carga.md`.

1. Leia as metas da spec (p95/p99, vazão, taxa de erro, tolerância de regressão). Se não houver meta e o humano não tiver pedido o teste, pare e diga isso.
2. Crie ou atualize o cenário versionado (k6 ou Locust) com aquecimento, thresholds em percentil e threshold de taxa de erro.
3. Recuse rodar contra produção ou contra API de terceiro (pagamento, e-mail, fiscal), mesmo em homologação. Confira a URL base e a configuração da aplicação. Exija stubs ou mocks. Só ordem explícita do humano muda isso.
4. Antes de rodar, mostre ao humano: o comando, a URL alvo, os limites (app em 1,5 CPU e 3 GB, gerador de carga fora e sozinho), o volume de dados e a duração. Peça confirmação. Não rode sem ela.
5. Com a confirmação, rode ao menos 3 rodadas e olhe a variação.
6. Compare com as metas e com a rodada anterior. Regressão só conta acima da tolerância e confirmada em nova rodada.
7. Relate a tabela antes x depois, a máquina, o cenário, as rodadas e o veredito.
