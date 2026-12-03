---
description: Qualquer mudança/feature/ajuste em projeto existente — entender, especificar, proteger, planejar
argument-hint: <descrição da mudança>
---
Siga a skill `lastro` (os passos essenciais estão abaixo). Mudança: $ARGUMENTS

1. CLASSIFIQUE: pequena / média / grande / ALTO RISCO (pagamentos e integrações fiscais/financeiras, permissões,
   dados pessoais e sensíveis, migração de banco, isolamento entre clientes se multi-tenant, e o que o AGENTS.md do
   projeto listar como ALTO RISCO). Diga a classificação e por quê.
2. ENTENDER (sem editar nada): use o subagente `pesquisador` para mapear o fluxo atual. Depois me explique com suas
   palavras o fluxo atual, o que muda e suas suposições. ESPERE minha confirmação.
3. SPEC: se a skill `tlc-spec-lean` estiver instalada, use-a; senão, escreva você mesmo (pequena: spec de 1 parágrafo
   com critérios). Uma pergunta por vez, com recomendação. Obrigatório cobrir: clientes/perfis afetados, comportamento
   que deve continuar igual, erros/bordas/duplicidade, dados sensíveis e logs (LGPD/GDPR ou lei aplicável),
   integrações (homologação × produção, idempotência), migração reversível/feature flag, fora de escopo.
   Critérios em EARS/Given-When-Then com valores concretos. Salve em `.specs/features/<nome>/`. ESPERE aprovação.
4. PROTEGER: primeiro crie a branch (`git switch -c feat/<nome>`), antes de escrever testes. Depois o subagente `engenheiro-testes` cria testes de caracterização da área (+ teste de isolamento entre
   clientes, se multi-tenant). Mostre verde.
5. PLANO: fatias verticais em fases; marque tarefas irreversíveis como PERGUNTAR ANTES; > 8 tarefas → até 3 lotes.
   ESPERE aprovação.
6. Ao aprovar, me diga para abrir sessão nova (`/clear`) e mandar:
   "Implemente .specs/features/<nome>/plan.md" (com a skill `tlc-implement`, se instalada; senão, o subagente
   `implementador` em lotes de 6 a 7 tarefas) — e depois `/lastro-pt:revisar`.
