# lastro

[English](README.md)

Um padrão de trabalho para agentes de IA em projetos de software, empacotado como plugin do Claude Code.

"Lastro" é o peso que mantém o barco estável em qualquer mar. Aqui, mantém o agente e o sistema que ele constrói estáveis em qualquer máquina e sob qualquer carga.

## Por que

Sozinhos, agentes de código tendem a:

- começar a codar sem spec aprovada;
- repetir uma abordagem que falha em vez de parar;
- alterar ou apagar testes para fazê-los passar;
- criar subagentes demais, abrir PRs enormes e gastar contexto até a qualidade cair;
- perder tudo quando a sessão acaba;
- entregar código correto que desmorona sob carga.

O lastro transforma a correção de cada um desses problemas em uma regra curta e verificável: quando parar, quanto trabalho é permitido ao mesmo tempo, o que significa "pronto", onde mora a memória e como medir performance antes de mexer.

## O diferencial

### Backpressure: quando o agente deve parar

O trabalho não avança diante de um sinal vermelho. Exemplos:

| Sinal | O que fazer |
|-------|-------------|
| Sem spec ou plano aprovado | Não codar. Pedir aprovação |
| Gate vermelho (lint, tipos, testes, build) | Parar e corrigir antes |
| Teste ainda falhando após 3 abordagens diferentes | Parar e perguntar ao humano |
| Mesma falha 2x com a mesma abordagem | Parar e relatar |
| Correção quebra outro teste | Stop-the-line. Nunca ajustar o outro teste |
| Ação irreversível (push, deploy, migração destrutiva) | Parar. Só com ordem explícita |
| Contexto acima de ~40% | Handoff e sessão nova |

### Limite de carga: tetos rígidos

| Recurso | Teto |
|---------|------|
| Subagentes vivos | 2 de execução + 1 de revisão |
| Lote de subagente | 6 a 7 tarefas |
| Lotes por feature | Até 3, em sequência |
| Subagente por tarefa / subagente criando subagente | Nunca |
| Pull request | Cerca de 300 linhas |
| Contexto | Seguro até ~40%; acima de 60% a qualidade cai |
| Uma tarefa por sessão | Sempre |

### Performance: medir antes de mexer

- Medir primeiro. Nada de micro-otimização, cache ou paralelismo sem medição que aponte o gargalo.
- Teste de carga como sensor, só quando a spec tiver meta de performance: cenário reproduzível no repositório, metas em p95/p99, vazão e taxa de erro (nunca média), rodando com 1,5 CPU e 3 GB para o gargalo aparecer cedo e o resultado ser comparável.
- Linha de base e eliminação: partir de um endpoint que devolve uma constante, recolocar o código real aos poucos, e o passo que derruba o número é o gargalo.
- Backpressure de sistema: filas, pools e buffers com limite; recusar com 429/503 e `Retry-After` em vez de acumular memória e latência; timeout em toda chamada externa e de banco; retry só em operação idempotente, com backoff exponencial, jitter e limite de tentativas.
- Checklist do revisor para os padrões mais caros: consulta N+1, lista sem limite, falta de índice, trabalho pesado dentro da requisição, cache sem invalidação.

## O fluxo

1. **Research**: só leitura. Mapear fluxo atual, arquivos, testes e riscos. Esperar confirmação.
2. **Spec**: o humano aprova. Critérios testáveis com valores concretos; cada um vira teste.
3. **Proteger**: em código existente, testes de caracterização, verdes, antes de qualquer mudança.
4. **Plano**: fatias verticais em fases. Cada tarefa traz critério, teste e gate. O humano aprova.
5. **Build**: sessão nova, contexto limpo. Teste falhando primeiro, código mínimo, gate verde, um commit.
6. **Verificar**: quem escreveu não verifica. Contexto limpo, evidência executável.
7. **Entregar**: PR pequeno. O humano revisa e faz o merge.
8. **Aprender**: atualizar a memória do projeto (`.specs/STATE.md`) para a próxima sessão começar informada.

O processo escala com o tamanho: mudança pequena leva spec inline; trabalho de alto risco (dinheiro, auth, dado pessoal, migração de banco, isolamento multi-tenant) leva o fluxo completo mais auditoria de segurança.

## Comandos

| Comando | Para que serve |
|---------|----------------|
| `/lastro-pt:iniciar` | Abre a sessão, carrega contexto, roteia o pedido |
| `/lastro-pt:mudanca` | Feature ou ajuste em projeto existente |
| `/lastro-pt:bug` | Correção com teste de reprodução primeiro |
| `/lastro-pt:revisar` | Revisão independente |
| `/lastro-pt:handoff` | Salva o estado em `.specs/STATE.md` |
| `/lastro-pt:aprender` | Transforma um erro em contexto permanente |
| `/lastro-pt:mapear-projeto` | Gera AGENTS.md e docs para um código existente |
| `/lastro-pt:novo-app` | Projeto do zero (PRD, fundação, roadmap, ciclos) |

## Agentes

| Agente | Papel |
|--------|-------|
| `pesquisador` | Somente leitura. Mapa curto do código com `arquivo:linha` antes de planejar |
| `implementador` | Executa um lote aprovado, com teste e commit por tarefa |
| `verificador` | Independente. Prova cada critério com comando; APROVADO ou REPROVADO |
| `revisor-codigo` | Cinco eixos: corretude, legibilidade, arquitetura, segurança, performance |
| `engenheiro-testes` | Testes a partir da spec, caracterização, lacunas de cobertura |
| `auditor-seguranca` | Entrada, authN/authZ, multi-tenant, segredos, dados sensíveis, dependências |
| `depurador` | Reproduzir, localizar, reduzir, corrigir, proteger. Nunca corrige sem teste que falha |

O lastro também define papéis por modelo (Fable, Opus, Sonnet, Haiku): quem orquestra, quem executa, quem revisa.

Na edição em inglês (`lastro`) os comandos são `/lastro:start`, `change`, `bug`, `review`, `handoff`, `learn`, `map-project`, `new-app`, e os agentes `researcher`, `implementer`, `verifier`, `code-reviewer`, `test-engineer`, `security-auditor`, `debugger`.

## Instalação

```bash
claude plugin marketplace add <owner>/lastro
claude plugin install lastro@lastro        # English
claude plugin install lastro-pt@lastro    # Português (Brasil)
```

Instale uma edição, não as duas.

## Uso por projeto

Instale só no projeto onde quiser usar:

```bash
claude plugin install lastro-pt@lastro --scope project   # Português (Brasil)
claude plugin install lastro@lastro --scope project      # English
```

Sem `--scope`, o plugin é instalado para o usuário e vale em todos os projetos. Com `--scope project`, fica registrado no `.claude/settings.json` do projeto:

```json
{
  "enabledPlugins": {
    "lastro-pt@lastro": true
  }
}
```

Use `"lastro@lastro": true` para a edição em inglês. O AGENTS.md ou CLAUDE.md do próprio projeto acrescenta stack, comandos e domínio, e prevalece em conflito.

## Contribuição

Veja [CONTRIBUTING.md](CONTRIBUTING.md) (em inglês). As edições em inglês e português devem ficar em paridade: mude as duas no mesmo PR.

## Créditos

Inspirado em [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) e em [Strix](https://github.com/usestrix/strix). Os papéis de code-reviewer, test-engineer e security-auditor são adaptados do primeiro. Atribuição e licença MIT em [NOTICE](NOTICE).
