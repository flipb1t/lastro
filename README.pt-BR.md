# lastro

[English](README.md)

O lastro mantém o sistema que você constrói estável sob carga e em máquinas modestas. É um plugin do Claude Code sobre a performance e o backpressure do software que o agente escreve.

"Lastro" é o peso que mantém um barco estável em qualquer mar.

## Por quê

Código pode estar correto e ainda assim cair sob carga. Causas comuns: otimizar por palpite, consulta sem índice, lista sem limite, chamada sem timeout, fila sem limite, retry que piora uma queda. O lastro transforma a correção de cada uma em uma regra curta e verificável. Limitar CPU e memória faz o gargalo aparecer cedo e torna os números comparáveis entre máquinas.

## As sete seções

1. **Regra-mãe: medir antes de mexer.** Nada de otimizar sem medição; profiler antes de palpite; uma mudança por vez; número antes x depois na mesma máquina e cenário.
2. **Metas na spec.** p95/p99, vazão, taxa de erro e tolerância de regressão, ou "sem meta de performance" registrado.
3. **Teste de carga como sensor.** Só com meta ou pedido. Cenário k6 ou Locust versionado, metas em percentil, app limitada a 1,5 CPU e 3 GB, gerador de carga fora do limite, dados realistas, nunca contra produção nem API de terceiro.
4. **Linha de base e eliminação.** Começar por um endpoint que devolve uma constante, recolocar o código real bloco a bloco; o passo que derruba o número é o gargalo.
5. **Backpressure e controle de fluxo.** Fila, pool e buffer com limite; 429/503 com `Retry-After` na saturação; timeout em tudo; retry só idempotente, com backoff e jitter, em uma camada.
6. **Checklist dos padrões que mais custam.** N+1 e falta de índice, lista sem limite, payload grande, trabalho pesado na requisição, cache sem TTL, conexão sem pool, I/O bloqueante, log no caminho quente.
7. **Observabilidade.** Log estruturado com id de correlação, trace, métricas de latência, vazão, erros e saturação.

## Comandos

| Comando | Para quê |
|---------|----------|
| `/lastro-pt:medir <alvo>` | Linha de base e eliminação para achar o gargalo de um endpoint ou fluxo |
| `/lastro-pt:carga <cenário>` | Monta ou roda teste de carga com limites; compara com metas e com a rodada anterior. Recusa produção e API de terceiro; pede confirmação antes de rodar |
| `/lastro-pt:auditar <escopo>` | Varredura somente leitura com o checklist e o backpressure; relatório por gravidade com `arquivo:linha` |

Agente: `revisor-performance`, somente leitura, aplica o checklist e o backpressure a um diff ou área.

A edição em inglês (`lastro`) usa `/lastro:measure`, `/lastro:load`, `/lastro:audit` e o agente `performance-reviewer`.

## Instalação

```bash
claude plugin marketplace add flipb1t/lastro
claude plugin install lastro-pt@lastro --scope project   # Português (Brasil)
claude plugin install lastro@lastro --scope project      # English
```

Instale uma edição, não as duas. Sem `--scope`, o plugin é instalado para o usuário e vale em todos os projetos. Com `--scope project`, fica registrado no `.claude/settings.json` do projeto.

## Exemplo de uso

```bash
/lastro-pt:medir POST /pedidos
/lastro-pt:carga perf/scenario.js
/lastro-pt:auditar src/pedidos
```

## Companheiro: keel

Como o agente trabalha (fluxo, gates, limites): https://github.com/flipb1t/keel

## Contribuição

Veja [CONTRIBUTING.md](CONTRIBUTING.md) (em inglês). As edições em inglês e português devem ficar em paridade: mude as duas no mesmo PR.

## Licença

MIT. Veja [LICENSE](LICENSE).
