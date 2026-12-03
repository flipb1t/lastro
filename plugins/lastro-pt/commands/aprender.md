---
description: Transforma um erro/correção desta sessão em contexto permanente (AGENTS.md, docs/ ou skill)
argument-hint: [o que a IA errou e qual é o certo]
---
Algo foi corrigido nesta sessão por falta de contexto: $ARGUMENTS (se vazio, identifique na conversa o que eu corrigi).

1. Escreva a regra em 1-2 linhas, no imperativo, com exemplo de caminho/arquivo real.
2. Decida onde mora:
   - regra que vale sempre e é curta → `AGENTS.md` do projeto, seção "Lições aprendidas" (mantenha o arquivo < 200 linhas)
   - detalhe de uma área (banco, API, frontend, testes, integração) → o `docs/<area>.md` correspondente
   - procedimento repetitivo com passos (ex.: gerar dado de teste, criar módulo novo) → proponha uma skill
3. Mostre o diff proposto e só grave depois do meu ok.
4. Se a mesma lição já existe, reforce/clarifique em vez de duplicar.
