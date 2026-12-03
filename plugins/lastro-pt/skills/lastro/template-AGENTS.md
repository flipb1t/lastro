# AGENTS.md (modelo para o projeto)

> Copie para a raiz do projeto (ou gere com `/lastro-pt:mapear-projeto`), preencha e mantenha em até 200 linhas.
> Só o que a IA NÃO descobre sozinha. Detalhes de área vão para `docs/<area>.md` e são apenas indexados aqui.

Este projeto segue o padrão lastro (skill `lastro`). Este arquivo acrescenta stack, comandos e domínio,
e PREVALECE em conflito com o padrão.

## Stack
- Linguagem/runtime: <NÃO ENCONTRADO>
- Framework(s): <NÃO ENCONTRADO>
- Banco de dados: <NÃO ENCONTRADO>
- Estrutura de pastas relevante: <NÃO ENCONTRADO>

## Comandos de gate
Substitua cada placeholder pelo comando real. Se não existir, deixe "NÃO ENCONTRADO" e pergunte ao humano.

| Gate | Comando |
|------|---------|
| Lint | NÃO ENCONTRADO |
| Tipos | NÃO ENCONTRADO |
| Testes | NÃO ENCONTRADO |
| Build | NÃO ENCONTRADO |
| Rodar localmente | NÃO ENCONTRADO |

Pronto só existe com evidência: comando, saída e exit code.

## Domínio
- Glossário curto dos termos do negócio: <preencher>
- Regras de negócio que a IA não deduz do código: <preencher>
- Perfis/permissões: <preencher>
- Integrações externas (homologação x produção): <preencher>

## ALTO RISCO neste projeto
Além do padrão (dinheiro, auth, dado pessoal/sensível, migração de banco, isolamento entre clientes), liste aqui
o que é crítico neste sistema. Mudança nestas áreas exige fluxo completo + `auditor-seguranca` + homologação.
- <ex.: módulo de pagamentos>
- <ex.: exportação de dados pessoais>

## Índice de docs
- `docs/arquitetura.md`, `docs/banco-de-dados.md`, `docs/api.md`, `docs/frontend.md`,
  `docs/testes.md`, `docs/integracoes.md`, `docs/dominio.md` (crie só os que fizerem sentido)
- Estado e roadmap: `.specs/STATE.md`, `.specs/ROADMAP.md`

## Lições aprendidas
Regras curtas, no imperativo, com caminho real. Lição repetida 2 vezes vira regra. Adicione com `/lastro-pt:aprender`.
- <vazio por enquanto>

## Padrão de trabalho
Este projeto segue o padrão lastro: fluxo Research, Spec, Proteger, Plano, Build, Verificar, Entregar, Aprender;
backpressure, limite de carga, gates e regras de performance conforme a skill `lastro`.
