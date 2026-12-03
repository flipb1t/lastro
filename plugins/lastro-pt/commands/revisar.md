---
description: Revisão independente em paralelo (verificador, revisor, testes, domínio, segurança) com veredito único
argument-hint: [caminho da spec/plano] [alto-risco]
---
Revise as mudanças atuais (`git diff` contra a branch principal). Spec/plano: $ARGUMENTS (se vazio, ache em `.specs/`).

FASE A — dispare em PARALELO, com o Agent tool, respeitando o limite de carga da skill `lastro` (rodadas de no
máximo 3 subagentes, nunca todos de uma vez; cada um só devolve o relatório):
1. `verificador` — prova cada critério da spec com comando/teste; tenta quebrar os testes.
2. `revisor-codigo` — 5 eixos + escopo (mudou algo fora da tarefa? criou padrão/abstração nova sem avisar?).
3. `engenheiro-testes` — lacunas de cobertura (feliz, borda, erro, permissão, outro cliente/tenant). Só análise, não escreva testes agora.
4. Agente de domínio do projeto, se existir em `.claude/agents/`.
5. `auditor-seguranca` — se tocar auth, permissões, upload, pagamentos/integrações fiscais ou financeiras, dados pessoais ou sensíveis, ou se pedi "alto-risco".

FASE B — consolide você mesmo (não delegue):
```
## Veredito: PRONTO PARA PR | AJUSTAR | BLOQUEADO
### Bloqueantes (corrigir antes do PR) — fonte + arquivo:linha
### Recomendados
### Riscos aceitos
### Evidências (comandos e resultados)
```
Não corrija nada nesta etapa. Pergunte se devo aplicar as correções.
