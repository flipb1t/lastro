---
description: Any change/feature/adjustment in an existing project — understand, specify, protect, plan
argument-hint: <description of the change>
---
Follow the `lastro` skill (the essential steps are below). Change: $ARGUMENTS

1. CLASSIFY: small / medium / large / HIGH RISK (payments and tax/financial integrations, permissions,
   personal and sensitive data, database migration, isolation between customers if multi-tenant, and whatever the
   project's AGENTS.md lists as HIGH RISK). State the classification and why.
2. UNDERSTAND (edit nothing): use the `researcher` subagent to map the current flow. Then explain to me in your own
   words the current flow, what changes and your assumptions. WAIT for my confirmation.
3. SPEC: if the `tlc-spec-lean` skill is installed, use it; otherwise write it yourself (small: 1-paragraph spec
   with criteria). One question at a time, with a recommendation. Must cover: affected customers/profiles, behavior
   that must stay the same, errors/edges/duplicates, sensitive data and logs (GDPR/LGPD or applicable law),
   integrations (sandbox × production, idempotency), reversible migration/feature flag, out of scope.
   Criteria in EARS/Given-When-Then with concrete values. Save in `.specs/features/<name>/`. WAIT for approval.
4. PROTECT: first create the branch (`git switch -c feat/<name>`), before writing tests. Then the `test-engineer` subagent creates characterization tests for the area (+ customer isolation test,
   if multi-tenant). Show them green.
5. PLAN: vertical slices in phases; mark irreversible tasks as ASK FIRST; > 8 tasks → up to 3 batches.
   WAIT for approval.
6. Once approved, tell me to open a new session (`/clear`) and send:
   "Implement .specs/features/<name>/plan.md" (with the `tlc-implement` skill, if installed; otherwise the
   `implementer` subagent in batches of 6 to 7 tasks) — and then `/lastro:review`.
