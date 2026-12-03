---
description: Corrige um bug — reproduz com teste que falha, acha a causa raiz, corrige mínimo, protege contra regressão
argument-hint: <descrição do bug + usuário/tenant/data/passos/request-response>
---
Bug: $ARGUMENTS

Use o subagente `depurador` (se a skill `debugging-and-error-recovery` estiver instalada, use-a também):
1. REPRODUZIR — escreva um teste que FALHA mostrando o bug. Se faltar dado para reproduzir (usuário, tenant/cliente,
   horário, passos, request/response), PARE e me peça. Não chute.
   Mostre o teste que falha e a causa provável; ESPERE meu ok.
2. LOCALIZAR — siga o dado até onde ele fica errado (logs, `git log -p`, `git bisect` se for regressão).
3. CORRIGIR — causa raiz, menor mudança possível, sem refatorar o entorno.
4. PROTEGER — o teste do passo 1 passa e fica na suíte. Rode a suíte toda + lint + typecheck + build.
5. Me mostre: causa raiz (arquivo:linha), teste, diff resumido, riscos. Após meu ok, commit `fix(<módulo>): <descrição>`.
Depois rode `/lastro-pt:revisar` (`verificador` + o agente de domínio do projeto, se existir em `.claude/agents/`, no mínimo).
