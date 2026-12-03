---
description: Maps an existing project and generates AGENTS.md (≤200 lines) + docs/ per area, from the real code
---
Goal: create the context the AI will use in this repository (progressive disclosure). Do NOT change code.

1. Launch `researcher` subagents in PARALLEL, one per area (adjust to the real folders), in rounds of at most 3
   at a time (load limit of the `lastro` skill):
   architecture/modules · database/entities/migrations · API/routes/validation/errors · frontend/components/forms ·
   tests (where they live, how to run, mocks) · external integrations (payments, email, storage, third-party services) ·
   domain (glossary).
   Each one returns: REAL patterns with `file:line` examples, commands, pitfalls, inconsistencies.
2. Run the commands found (lint, typecheck, test, build) and record whether they pass.
3. Write:
   - `AGENTS.md` (use the `template-AGENTS.md` file of the `lastro` skill (load the `lastro` skill if it isn't loaded yet); max. 200 lines; only what the AI cannot discover on its own + index to docs/)
   - `docs/architecture.md`, `docs/database.md`, `docs/api.md`, `docs/frontend.md`, `docs/tests.md`,
     `docs/integrations.md`, `docs/domain.md` — each one short, with "do it this way" (real example) and "don't".
4. List in a final section: areas WITHOUT tests, inconsistencies between modules, risks. Do not fix — only report.
5. Show me a summary and wait for my review before committing (`docs: project map for agents`).
