---
description: Mapeia um projeto existente e gera AGENTS.md (≤200 linhas) + docs/ por área, a partir do código real
---
Objetivo: criar o contexto que a IA vai usar neste repositório (progressive disclosure). NÃO altere código.

1. Dispare subagentes `pesquisador` em PARALELO, um por área (ajuste às pastas reais), em rodadas de no máximo 3
   por vez (limite de carga da skill `lastro`):
   arquitetura/módulos · banco/entidades/migrações · API/rotas/validação/erros · frontend/componentes/formulários ·
   testes (onde ficam, como rodar, mocks) · integrações externas (pagamentos, e-mail, storage, serviços de terceiros) ·
   domínio (glossário).
   Cada um devolve: padrões REAIS com exemplos `arquivo:linha`, comandos, armadilhas, inconsistências.
2. Rode os comandos encontrados (lint, typecheck, test, build) e registre se passam.
3. Escreva:
   - `AGENTS.md` (use o arquivo `template-AGENTS.md` da skill `lastro` (carregue a skill `lastro` se ainda não estiver carregada); máx. 200 linhas; só o que a IA não descobre sozinha + índice para docs/)
   - `docs/arquitetura.md`, `docs/banco-de-dados.md`, `docs/api.md`, `docs/frontend.md`, `docs/testes.md`,
     `docs/integracoes.md`, `docs/dominio.md` — cada um curto, com "faça assim" (exemplo real) e "não faça".
4. Liste numa seção final: áreas SEM teste, inconsistências entre módulos, riscos. Não corrija — só reporte.
5. Me mostre um resumo e espere eu revisar antes de commitar (`docs: mapa do projeto para agentes`).
