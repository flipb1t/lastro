---
description: Independent parallel review (verifier, reviewer, tests, domain, security) with a single verdict
argument-hint: [spec/plan path] [high-risk]
---
Review the current changes (`git diff` against the main branch). Spec/plan: $ARGUMENTS (if empty, find it in `.specs/`).

PHASE A — launch IN PARALLEL, with the Agent tool, respecting the load limit of the `lastro` skill (rounds of at
most 3 subagents, never all at once; each one only returns the report):
1. `verifier` — proves each spec criterion with a command/test; tries to break the tests.
2. `code-reviewer` — 5 axes + scope (did it change anything outside the task? did it create a new pattern/abstraction without telling?).
3. `test-engineer` — coverage gaps (happy, edge, error, permission, other customer/tenant). Analysis only, do not write tests now.
4. The project's domain agent, if one exists in `.claude/agents/`.
5. `security-auditor` — if it touches auth, permissions, upload, payments/tax or financial integrations, personal or sensitive data, or if I asked for "high-risk".

PHASE B — consolidate yourself (do not delegate):
```
## Verdict: READY FOR PR | ADJUST | BLOCKED
### Blockers (fix before the PR) — source + file:line
### Recommended
### Accepted risks
### Evidence (commands and results)
```
Do not fix anything at this stage. Ask whether I should apply the fixes.
