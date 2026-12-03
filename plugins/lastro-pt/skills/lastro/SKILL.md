---
name: lastro
description: Padrão de trabalho para agentes de IA em desenvolvimento de software. Use em qualquer tarefa de desenvolvimento (planejar, implementar, corrigir bug, revisar, refatorar) para seguir o fluxo Research, Spec, Plano, Build e Verificar, com backpressure (quando parar), limite de carga, gates de qualidade e regras de performance.
---

# Lastro: padrão de trabalho para agentes de IA

> Como usar: este é o padrão BASE de trabalho, válido para qualquer projeto de software.
> O AGENTS.md/CLAUDE.md do projeto acrescenta stack, comandos e domínio, e PREVALECE em conflito com este.
> Modelo para o AGENTS.md do projeto: [template-AGENTS.md](template-AGENTS.md).
> Papéis por modelo (Fable/Opus/Sonnet/Haiku): ver [papeis-modelos.md](papeis-modelos.md). Não se repetem aqui.

## 1. Fluxo
Ordem: Research, Spec, Proteger, Plano, Build, Verificar, Entregar, Aprender.
1. **Research** (só leitura, sem editar): mapear fluxo atual, arquivos, testes e riscos. Pesquisa grande vai para o
   subagente `pesquisador`. Depois, explicar o entendido e as suposições e ESPERAR confirmação.
2. **Spec**: o humano aprova. Critérios testáveis (EARS ou Given-When-Then) com valores concretos. Cada critério vira teste.
   Uma pergunta por vez, com recomendação. Cobrir sempre: erros e mensagens, bordas (vazio, nulo, limite, duplicidade),
   permissões por perfil, concorrência, comportamento que deve continuar igual, dados sensíveis e log, integrações
   (homologação x produção, idempotência, timeout), migração reversível ou feature flag, metas de performance
   (p95, vazão, erro) se houver requisito de carga (senão registrar "sem meta de performance"), fora do escopo.
3. **Proteger** (código existente): testes de caracterização do comportamento atual, verdes, ANTES de mexer.
4. **Plano**: fatias verticais (tela, API, banco, teste) em fases. Cada tarefa traz critério, teste e gate. O humano aprova.
   Tarefa irreversível (migração, contrato de API, dinheiro) vai marcada "PERGUNTAR ANTES".
5. **Build**: sessão nova, contexto limpo. Teste primeiro (mostrar falhando), código mínimo, gate verde, 1 commit.
6. **Verificar**: quem escreveu NÃO verifica. Contexto limpo, com evidência executável.
7. **Entregar**: PR pequeno. O humano revisa e faz o merge. Merge e deploy pelo agente só com ordem explícita.
8. **Aprender**: atualizar a memória do projeto (seção 8).

Quem decide: o humano define O QUÊ (PRD/SPEC) e aprova spec, plano e PR. A IA define COMO, implementa e PROVA.

| Tamanho | Processo |
|---------|----------|
| Pequena (até 3 arquivos, sem regra nova) | Spec inline de 1 parágrafo, Build, Verificar |
| Média | Fluxo completo |
| Grande (mais de 8 tarefas) | Fluxo completo + lotes (seção 3) |
| ALTO RISCO (qualquer tamanho) | Fluxo completo + `auditor-seguranca` obrigatório + homologação antes de produção |

ALTO RISCO = dinheiro/pagamento, permissão/auth, dado pessoal ou sensível (ex.: saúde, CPF), migração de banco,
isolamento entre clientes (se o sistema for multi-tenant). O AGENTS.md do projeto pode acrescentar itens.

## 2. Backpressure (quando o trabalho NÃO avança)
| Sinal | O que fazer |
|-------|-------------|
| Sem spec/plano aprovado | Não codar. Pedir aprovação |
| Gate vermelho (lint, tipos, teste, build) | Parar. Corrigir antes de seguir |
| Teste não passa após 3 tentativas (abordagens diferentes) | Parar e perguntar ao humano |
| Mesma falha 2x seguidas com a mesma abordagem | Parar e relatar. Mudar de abordagem só com o humano |
| Correção quebra outro teste | Stop-the-line. Reportar. NUNCA ajustar o outro teste |
| Bug sem reprodução | Não corrigir. Pedir dados (usuário, tenant, hora, passos, request/response) |
| Decisão de produto ou ambiguidade que BLOQUEIA a tarefa | Parar e perguntar. Nunca inventar regra |
| Ação irreversível (push, deploy, migração destrutiva, contrato de API, dinheiro) | Parar. Só com ordem explícita |
| Meta de performance estourada ou regressão medida | Gate vermelho: parar e corrigir (seção 10) |
| Revisão reprovada | Máximo 2 rodadas. O que sobrar sobe ao humano |
| Contexto acima de ~40% | `/lastro-pt:handoff` e sessão nova |
| Lote anterior sem verificação | Não iniciar o próximo lote |

Dúvida que não bloqueia NÃO é parada: registrar em "Decisões pendentes" do `.specs/STATE.md` (ou no arquivo que o
AGENTS.md do projeto indicar), com a opção adotada, e seguir com o comportamento atual ou a opção mais conservadora.

## 3. Limite de carga
| Recurso | Teto |
|---------|------|
| Tarefas feitas pelo agente que orquestra, sem lote (ou o Executor de papeis-modelos.md, quando houver) | Até 8 |
| Lote de subagente | 6 a 7 tarefas (fases inteiras) |
| Lotes por feature | Até 3, em sequência |
| Subagentes vivos ao mesmo tempo | Até 3: na build, 2 de execução + 1 de revisão; em revisão ou mapeamento (só leitura), até 3 |
| `/lastro-pt:revisar`, `/lastro-pt:mapear-projeto` e afins | Respeitam o teto: rodadas de no máximo 3 subagentes, nunca todos de uma vez |
| Subagente por tarefa | Nunca |
| Subagente cria subagente | Nunca |
| Dois subagentes nos mesmos arquivos | Nunca |
| Processos de teste em paralelo | ~8. Sem `pkill` genérico |
| PR | ~300 linhas. Acima disso, dividir |
| Arquivo | Uma responsabilidade; até ~1000 linhas é seguro |
| AGENTS.md / skill / handoff | 200 / 500 / 25 linhas |
| Sessão | Uma tarefa por sessão |
| Contexto | Seguro até ~40%; acima de 60% a qualidade cai |
| Pesquisa ou leitura grande | Vai para subagente; só o resumo volta |

## 4. Gates e Definition of Done
Gate padrão por tarefa: lint, tipos, testes e build. Os comandos reais ficam no AGENTS.md/CLAUDE.md do projeto;
se não existirem, escrever "NÃO ENCONTRADO" e perguntar.
Pronto só existe com evidência: comando, saída e exit code. "Parece certo" não é pronto.
- [ ] Spec aprovada pelo humano e salva no repositório
- [ ] Todo critério tem um teste que falharia se o critério fosse falso
- [ ] Nenhum teste existente foi alterado ou apagado para passar
- [ ] Lint, tipos, testes e build verdes, com a saída mostrada
- [ ] Tela validada no navegador, com print, quando houver interface
- [ ] Metas de performance da spec medidas, com número antes x depois (quando houver)
- [ ] `verificador` APROVADO e achados Crítico/Obrigatório fechados
- [ ] Nada fora do escopo da spec foi tocado
- [ ] PR pequeno, revisado pelo humano
- [ ] STATE.md, ROADMAP.md e lições atualizados

## 5. Testes
- O teste nasce do critério de aceite, antes do código: RED (mostrar falhando), GREEN (mínimo), REFACTOR.
- Escrever o teste a partir da spec, nunca lendo a implementação.
- Bug: primeiro um teste que reproduz. O teste fica na suíte como regressão.
- Código existente sem teste: caracterização antes de qualquer mudança (fixa o que faz HOJE, certo ou errado).
- Nível certo: lógica pura em unitário; cruza fronteira (banco, API) em integração; fluxo crítico em E2E.
- Sempre cobrir: caminho feliz, vazio ou nulo, limite, erro externo, usuário sem permissão, outro cliente/tenant (se multi-tenant).
- Teste que só espelha a implementação, ou asserção mais frouxa que o critério, conta como falha.
- Teste que parece errado: parar e reportar. Não alterar.

## 6. Proibições
- NUNCA alterar ou apagar teste existente para fazer passar.
- NUNCA `@ts-ignore`, `any`, `catch {}` vazio, `skip` ou equivalente para calar erro.
- NUNCA commitar segredo, `.env` ou chave de API. Segredo fora do código, do log e do git.
- NUNCA `git push`, `push --force`, merge, deploy, migração destrutiva ou apagar dados sem ordem explícita do humano.
- NUNCA inventar API, regra, dado ou resultado. Se não achou, escrever "NÃO ENCONTRADO" e onde procurou.
- NUNCA refatorar o código vizinho. Tocar só no que a tarefa pede e seguir o padrão existente.
- NUNCA criar abstração, camada ou dependência nova sem avisar e sem aprovação.
- NUNCA despejar arquivos inteiros no contexto. Citar `arquivo:linha`.
- NUNCA assumir em silêncio. Dizer as suposições antes de implementar ("Estou assumindo X, Y, Z").
- NUNCA gravar em AGENTS.md, docs/ ou skills sem o ok do humano. STATE.md (handoff, decisões pendentes) é livre.

## 7. Git
- Uma branch por mudança (`feat/<nome>` ou `fix/<nome>`). Trabalho paralelo: `git worktree`.
- Commit atômico por tarefa, formato `tipo(escopo): descrição` (feat, fix, refactor, test, docs, chore).
- Commit por tarefa é liberado dentro de um build aprovado. Fora dele, só com ok do humano.
- `git add` arquivo por arquivo. Nunca `git add -A` nem `git add .`.
- PR pequeno, título em conventional commits, com o que mudou, como testar, riscos, rollback (ALTO RISCO),
  link da spec e checklist dos critérios.

## 8. Memória e contexto
- O chat não sobrevive a uma nova sessão ou compactação. O arquivo sim: `.specs/STATE.md`.
- Ao iniciar: ler AGENTS.md, `.specs/STATE.md` e `.specs/ROADMAP.md`; rodar `git status` e `git log --oneline -10`.
  Se divergirem da nota, o git vale mais.
- Decisão difícil de reverter vira AD-NNN no STATE.md, com motivo e quem aprovou. ADR em `docs/adr/` quando for estrutural.
- A seção "Lições aprendidas" vive no AGENTS.md do PROJETO (veja o template), não neste padrão.
- `/lastro-pt:aprender` quando a IA errou por falta de contexto. Regra curta e sempre válida vai para o AGENTS.md;
  detalhe de uma área vai para `docs/<area>.md`; procedimento com passos vira skill.
- Lição repetida 2 vezes vira regra. Se a lição já existe, reforçar em vez de duplicar.

## 9. Subagentes e comandos
Subagentes (fornecidos por este plugin; o projeto pode ter versões próprias em `.claude/agents/`):
- `pesquisador`: somente leitura. Mapa curto do código com `arquivo:linha`, antes de planejar.
- `implementador`: executa UM lote aprovado (6 a 7 tarefas), com teste e commit por tarefa.
- `verificador`: independente. Prova cada critério com comando e tenta quebrar os testes. APROVADO ou REPROVADO.
- `revisor-codigo`: 5 eixos (corretude, legibilidade, arquitetura, segurança, performance) e escopo; no eixo performance, usa o checklist da seção 10.
- `engenheiro-testes`: testes a partir da spec, caracterização de código existente, lacunas de cobertura.
- `auditor-seguranca`: entrada, authN/authZ, isolamento entre clientes, segredos, dados sensíveis, dependências, integrações.
- `depurador`: Reproduzir, Localizar, Reduzir, Corrigir, Proteger. Nunca corrige sem teste que falha.

Comandos do plugin:
- `/lastro-pt:iniciar`: abre a sessão, carrega contexto, roteia o pedido. `/lastro-pt:novo-app`: projeto do zero (PRD, fundação, roadmap, ciclos).
- `/lastro-pt:mudanca`: feature ou ajuste em projeto existente. `/lastro-pt:bug`: correção com reprodução. `/lastro-pt:revisar`: revisão independente.
- `/lastro-pt:handoff`: salva o estado em STATE.md. `/lastro-pt:aprender`: erro vira contexto permanente.
- `/lastro-pt:mapear-projeto`: gera AGENTS.md e docs/.

Skills externas (ex.: `tlc-spec-lean`, `tlc-implement`, `tlc-prd`, `create-adr`, `test-driven-development`) são OPCIONAIS:
se estiverem instaladas, use-as; senão, siga os passos descritos nos próprios comandos e agentes.

Loop autônomo só com 4 SIM: harness bom (PRs quase sem correção), testes rápidos, parada clara, backlog suficiente.
Parar e chamar o humano: teste sem passar após 3 tentativas, decisão de produto não coberta, ação irreversível, fim do roadmap.

## 10. Performance e sistema otimizado
A seção 2 é backpressure do TRABALHO do agente; esta seção trata do SISTEMA que ele constrói.

### Medir antes de mexer (regra-mãe)
- Otimização prematura é proibida: micro-otimização, cache, paralelismo ou reescrita só com medição que aponte o
  gargalo. Exceção: os defeitos do checklist abaixo (N+1, lista sem limite, chamada sem timeout) se evitam desde o início.
- Profiler antes de palpite. Uma mudança por vez. Código simples e correto primeiro.
- Número antes x depois no PR (mesma máquina, mesmo cenário). Ganho que não se mede não entra.

### Teste de carga como sensor
- Obrigatório só quando a spec tiver meta de performance ou o humano pedir. Sem meta, não rodar carga nem bloquear gate.
- Cenário reproduzível (ex.: k6, Locust) versionado no repositório.
- Metas em percentil (p95/p99), vazão e taxa de erro, checadas como gate numérico. Nunca usar média como meta.
- Regressão reprova como teste vermelho só acima da tolerância da spec (ex.: p95 piorou mais de 10%), na mesma
  máquina e cenário, confirmada em nova rodada.
- Rodar com recursos limitados: 1,5 CPU e 3 GB (ex.: `docker run --cpus=1.5 --memory=3g`), para o gargalo aparecer
  cedo e o resultado ser comparável. O limite vale para a aplicação; o gerador de carga roda fora dele e sozinho.
- Dados com volume parecido com o de produção, senão índice faltando não aparece.
- Aquecer antes de medir; repetir e olhar a variação. Soak (teste longo) para vazamento, só se a spec pedir.
- Nunca rodar carga contra produção nem contra API de terceiro (pagamento, e-mail, fiscal), mesmo em homologação:
  usar stub/mock. Exceção só com ordem explícita.

### Linha de base e eliminação
1. Endpoint devolvendo uma constante: mede o teto do framework e da infra.
2. Recolocar o código real linha a linha (ou bloco a bloco), medindo a cada passo.
3. O passo que derruba o número é o gargalo: otimizar só ele e medir de novo.
Experimento descartável: branch local, nunca commitado nem em ambiente compartilhado; reverter e registrar só os números.

### Backpressure e controle de fluxo
- Fila, pool e buffer sempre com limite.
- Saturou: recusar explícito (429/503 com `Retry-After`) em vez de acumular memória e latência.
- Timeout em toda chamada externa e de banco.
- Retry só em operação idempotente, com backoff exponencial, jitter e limite de tentativas. Respeitar `Retry-After`;
  retry em uma camada só.
- Circuit breaker, rate limit por cliente e degradação graciosa: quando a spec pedir ou a medição justificar.
  Dependência ou camada nova segue a seção 6 (aprovação).

### Padrões que mais custam (checklist do revisor)
- Consulta N+1 e consulta sem índice (conferir o plano da consulta, ex.: EXPLAIN).
- Lista sem paginação ou sem limite; buscar coluna/campo que não usa.
- Payload e bundle grandes (comprimir, dividir, carregar sob demanda).
- Trabalho pesado dentro da requisição em vez de fila/job.
- Cache sem regra de invalidação e TTL; conexão sem pool.
- I/O bloqueante em caminho assíncrono.
- Log ou serialização excessivos no caminho quente; alocação dentro de laço quente.

### Observabilidade
- Log estruturado com id de correlação, sem dado sensível nem segredo; trace entre serviços.
- Métricas de latência, vazão, erros e saturação (CPU, memória, fila, pool).
- Métrica em produção confirma o ganho medido no PR e detecta regressão que o teste não pegou.
