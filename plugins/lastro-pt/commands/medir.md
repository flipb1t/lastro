---
description: Achar o gargalo de um endpoint ou fluxo com linha de base e eliminação, medindo antes de mudar qualquer coisa
argument-hint: <endpoint ou fluxo a medir>
---

Alvo: $ARGUMENTS

Siga a skill lastro, seções 1 e 4. Meça antes de qualquer mudança.

1. Confirme o alvo e a meta de performance na spec (p95/p99, vazão, taxa de erro). Se não houver meta, diga isso e pergunte ao humano se deve continuar.
2. Monte a execução com os limites da skill (1,5 CPU e 3 GB para a aplicação; gerador de carga fora do limite). Nunca rode contra produção nem contra API de terceiro, mesmo em homologação; use stubs. Antes de rodar, mostre o comando, a URL alvo, os limites e a duração e peça confirmação. Não rode sem ela.
3. Linha de base: meça uma versão do endpoint que devolve uma constante. É o teto do framework e da infraestrutura.
4. Recoloque o código real bloco a bloco, medindo após cada passo. Faça isso em branch local descartável. Nunca commite e nunca use ambiente compartilhado.
5. O passo que derruba o número é o gargalo. Use um profiler para confirmar a causa.
6. Relate: tabela de passos com números, o gargalo, a evidência e uma única mudança proposta. Não aplique sem aprovação do humano.
7. Reverta a branch do experimento. Guarde só os números.
