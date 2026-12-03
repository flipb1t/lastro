---
description: Creates an application from scratch following the standard (PRD → foundation → roadmap → spec/plan/build/verify cycles)
argument-hint: <app idea in a few sentences>
---
Follow the `lastro` skill and the `template-AGENTS.md` file of the `lastro` skill (load the `lastro` skill if it isn't loaded yet) (the essential steps are below).
Idea: $ARGUMENTS

Rules for this run:
- Work PHASE by PHASE. At the end of each phase, show the result and wait for my "ok" before the next one.
- In phases 1 and 2 do NOT write feature code.

PHASE 1 — Discovery: if the `tlc-prd` (or `interview-me`) skill is installed, use it; otherwise interview me
yourself. One question at a time, with a recommendation. Cover: profiles/permissions, flows, errors and edges,
privacy and personal data (GDPR/LGPD or applicable law), integrations, out of scope, success metric. Save `docs/PRD.md`.

PHASE 2 — Foundation: propose the simplest stack (2 options + a recommendation per decision) → after approval record
the decisions as ADRs in `docs/adr/` (with the `create-adr` skill, if installed) → create a skeleton with lint, typecheck,
tests (unit+integration), Playwright if there is a UI, CI, `.env.example` → run everything and show the output → record the
project constraints in `CONSTRAINTS.md` (with `constraint-driven-development`, if installed) → fill in `AGENTS.md`
(≤200 lines, from the `template-AGENTS.md` file of the `lastro` skill) and `docs/architecture.md`, `docs/tests.md`, `docs/domain.md`
→ create `.specs/ROADMAP.md`.

PHASE 3 — For the 1st roadmap item: `researcher` subagent → spec + plan + checks (with `tlc-spec-lean`, if
installed; otherwise follow the Workflow section of the `lastro` skill) → present it to me for approval.
After I approve, tell me to open a new session and run the implementation (`tlc-implement`, if installed; otherwise
the `implementer` subagent).
