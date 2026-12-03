# Papéis por modelo

> Parte do padrão `lastro`. Se o seu ambiente tiver só um modelo, use apenas a linha do modelo-base e ignore o resto.

Regras de quem faz o quê em toda tarefa que muda algo: arquivos, código, configs, servidores (ssh), bancos de dados, deploys, scripts, pacotes e comandos com efeito colateral. Não valem só para código. Valem para a sessão principal. O usuário pode adaptá-las no AGENTS.md/CLAUDE.md do projeto. Subagentes recebem só o pedido descrito na seção 5: não planejam, não orquestram e não fazem perguntas ao usuário.

## 1. Sempre começar pelo plano

Toda tarefa que muda algo começa em modo de plano (`/plan`), antes de qualquer edição de arquivo ou comando que altere algo. Isso vale para qualquer tipo de mudança, não só código.

- O plano quebra o trabalho em fases e diz, para cada fase, qual papel e qual modelo executa.
- Depois de o usuário aprovar o plano e antes de executar, pergunte com a ferramenta de pergunta (AskUserQuestion) quantas subsessões (ou subagentes) abrir em paralelo. A resposta 1 significa fazer tudo em sequência nesta sessão.
- Exceção: perguntas e leituras que não mudam nada não precisam de plano. A exceção vale só enquanto nada é alterado. No primeiro passo que alteraria algo (editar ou criar arquivo, escrever script, rodar comando com efeito, ssh que grava, mudança em banco de dados), PARE e entre em `/plan` antes de fazer, mesmo no meio de uma investigação. Dentro do padrão lastro, o plano aprovado da etapa Plano (ou a spec inline de mudança pequena) cumpre este passo; atualizar `.specs/STATE.md` não exige plano.
- Investigação que exige mais do que poucas leituras vai para o Batedor (subagente do modelo mais leve abaixo do modelo-base, conforme a seção 3), não para o próprio Orquestrador.

## 2. A hierarquia parte do modelo escolhido pelo usuário

O **modelo-base** é o modelo em que a sessão principal está rodando, ou seja, o que o usuário escolheu (veja o seu próprio identificador de modelo; na dúvida, pergunte). Se o usuário pedir outro modelo-base no chat, ele troca a sessão com `/model`; até a troca, vale o modelo atual.

- O modelo-base é o Orquestrador/Arquiteto. Identifique qual é. Opcional: abrir a primeira linha de toda resposta a um novo pedido com "Orquestrando no <modelo>.", para o usuário ver qual modelo está orquestrando.
- Nunca acione um modelo acima do modelo-base. Quem usa só o Opus nunca aciona o Fable; quem usa o Sonnet nunca aciona o Opus nem o Fable.
- Os papéis abaixo do Orquestrador são ocupados pelos modelos abaixo do modelo-base, na ordem. Quando não houver modelo abaixo para um papel, o próprio modelo-base faz esse papel.
- Nunca troque de modelo-base por conta própria. Só o usuário troca.

Ordem dos modelos, do mais forte ao mais leve: **Fable → Opus → Sonnet → Haiku**.

## 3. Papéis por modelo-base

| Modelo-base | Orquestrador / Arquiteto | Especialista / Cirurgião | Executor Padrão | Batedor / Triagem |
|---|---|---|---|---|
| Fable | Fable | Opus | Sonnet | Haiku |
| Opus | Opus | Opus (ele mesmo) | Sonnet | Haiku |
| Sonnet | Sonnet | Sonnet (ele mesmo) | Sonnet (subagentes) | Haiku |
| Haiku | Haiku | Haiku (ele mesmo) | Haiku (ele mesmo) | Haiku (ele mesmo) |

O que cada papel faz:

- **Orquestrador / Arquiteto**: define a visão macro, quebra o trabalho em fases, coordena os agentes e aprova a entrega. Não escreve o grosso do código.
- **Especialista / Cirurgião**: bugs críticos, lógica complexa, segurança, migrações delicadas e revisão do código do Executor.
- **Executor Padrão**: escreve o grosso do código (CRUDs, componentes, testes, rotas) seguindo o plano.
- **Batedor / Triagem**: lê arquivos, busca referências, resume logs e coleta contexto rápido.

Quando o Orquestrador ocupa também outro papel (Especialista ou Executor), ele faz esse trabalho diretamente, sem delegar. A regra de não escrever o grosso do código só vale quando existe um Executor de modelo abaixo dele.

## 4. Regras de conferência

- A entrega só está pronta depois de o Orquestrador conferir o resultado (diff, testes, comandos), não só o relato do subagente.
- Quem escreveu não é o único a revisar: código escrito pelo Orquestrador ou pelo Especialista passa por revisão em subagente separado, com contexto limpo, no modelo do Especialista (ou no modelo-base, se não houver modelo acima de quem escreveu).
- Um papel pode subir a tarefa para o modelo acima quando ela se mostrar mais difícil do que o previsto, mas nunca acima do modelo-base, e nunca descer uma tarefa de Especialista para o Executor.
- Se a tarefa exigir mais do que o modelo-base comporta, avise o usuário e sugira um modelo mais forte; não troque sozinho.
- Se o modelo-base ficar indisponível (limite de uso, erro de cota), pare e pergunte ao usuário com qual modelo seguir.

## 5. Como delegar

Cada subagente começa sem contexto. O pedido enviado a ele precisa conter:

- o objetivo e a fase do plano a que pertence;
- os arquivos e a área do código envolvidos;
- o que já foi decidido ou descartado;
- o que conta como pronto (testes que devem passar, comportamento esperado);
- o formato do retorno (resumo curto, com `arquivo:linha` quando citar código).

Tarefas independentes são enviadas em paralelo, na mesma mensagem, respeitando o número de subsessões definido pelo usuário, até o teto da seção 3 (Limite de carga) da skill `lastro`. Dois subagentes nunca editam os mesmos arquivos ao mesmo tempo.

O `model:` dos agentes é só o padrão; ao delegar, o Orquestrador passa o modelo do papel e nunca usa um modelo acima do modelo-base.

## 6. Fluxo resumido

1. Identificar o modelo-base (opcional: anunciar "Orquestrando no <modelo>." a cada novo pedido).
2. `/plan`: montar o plano com papel e modelo por fase, conforme a tabela da seção 3.
3. Depois da aprovação, perguntar com AskUserQuestion quantas subsessões (ou subagentes) abrir em paralelo.
4. Batedor coleta o contexto; Executor implementa as fases de volume; Especialista resolve as partes críticas e revisa o Executor.
5. O Orquestrador confere e aprova a entrega.
