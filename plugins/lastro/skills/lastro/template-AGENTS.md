# AGENTS.md (template for the project)

> Copy to the project root (or generate with `/lastro:map-project`), fill in and keep it under 200 lines.
> Only what the AI does NOT discover on its own. Area details go in `docs/<area>.md` and are only indexed here.

This project follows the lastro standard (`lastro` skill). This file adds stack, commands and domain,
and PREVAILS over the standard in case of conflict.

## Stack
- Language/runtime: <NOT FOUND>
- Framework(s): <NOT FOUND>
- Database: <NOT FOUND>
- Relevant folder structure: <NOT FOUND>

## Gate commands
Replace each placeholder with the real command. If it does not exist, leave "NOT FOUND" and ask the human.

| Gate | Command |
|------|---------|
| Lint | NOT FOUND |
| Types | NOT FOUND |
| Tests | NOT FOUND |
| Build | NOT FOUND |
| Run locally | NOT FOUND |

Done only exists with evidence: command, output and exit code.

## Domain
- Short glossary of business terms: <fill in>
- Business rules the AI cannot deduce from the code: <fill in>
- Profiles/permissions: <fill in>
- External integrations (sandbox x production): <fill in>

## HIGH RISK in this project
Besides the standard (money, auth, personal/sensitive data, database migration, isolation between customers), list here
what is critical in this system. Changes in these areas require the full flow + `security-auditor` + sandbox testing.
- <e.g.: payments module>
- <e.g.: personal data export>

## Docs index
- `docs/architecture.md`, `docs/database.md`, `docs/api.md`, `docs/frontend.md`,
  `docs/tests.md`, `docs/integrations.md`, `docs/domain.md` (create only the ones that make sense)
- State and roadmap: `.specs/STATE.md`, `.specs/ROADMAP.md`

## Lessons learned
Short rules, imperative, with a real path. A lesson repeated twice becomes a rule. Add with `/lastro:learn`.
- <empty for now>

## Work standard
This project follows the lastro standard: Research, Spec, Protect, Plan, Build, Verify, Deliver, Learn workflow;
backpressure, load limits, gates and performance rules as in the `lastro` skill.
