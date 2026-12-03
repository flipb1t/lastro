---
description: Cria uma aplicação do zero seguindo o padrão (PRD → fundação → roadmap → ciclos spec/plan/build/verify)
argument-hint: <ideia do app em poucas frases>
---
Siga a skill `lastro` e o arquivo `template-AGENTS.md` da skill `lastro` (carregue a skill `lastro` se ainda não estiver carregada) (os passos essenciais estão abaixo).
Ideia: $ARGUMENTS

Regras desta execução:
- Trabalhe FASE por FASE. Ao fim de cada fase, mostre o resultado e espere meu "ok" antes da próxima.
- Nas fases 1 e 2 NÃO escreva código de feature.

FASE 1 — Descoberta: se a skill `tlc-prd` (ou `interview-me`) estiver instalada, use-a; senão, entreviste-me você
mesmo. Uma pergunta por vez, com recomendação. Cubra: perfis/permissões, fluxos, erros e bordas, privacidade e dados
pessoais (LGPD/GDPR ou lei aplicável), integrações, fora de escopo, métrica de sucesso. Salve `docs/PRD.md`.

FASE 2 — Fundação: proponha a stack mais simples (2 opções + recomendação por decisão) → após aprovação registre
as decisões como ADRs em `docs/adr/` (com a skill `create-adr`, se instalada) → crie esqueleto com lint, typecheck,
testes (unit+integração), Playwright se houver tela, CI, `.env.example` → rode tudo e mostre a saída → registre as
restrições do projeto em `CONSTRAINTS.md` (com `constraint-driven-development`, se instalada) → preencha `AGENTS.md`
(≤200 linhas, a partir de o arquivo `template-AGENTS.md` da skill `lastro` (carregue a skill `lastro` se ainda não estiver carregada)) e `docs/arquitetura.md`, `docs/testes.md`, `docs/dominio.md`
→ crie `.specs/ROADMAP.md`.

FASE 3 — Para o 1º item do roadmap: subagente `pesquisador` → spec + plano + checks (com `tlc-spec-lean`, se
instalada; senão, siga a seção Fluxo da skill `lastro`) → me apresente para aprovação.
Depois que eu aprovar, diga-me para abrir sessão nova e rodar a implementação (`tlc-implement`, se instalada; senão,
o subagente `implementador`).
