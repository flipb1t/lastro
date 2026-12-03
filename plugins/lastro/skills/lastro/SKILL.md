---
name: lastro
description: Work standard for AI agents in software development. Use in any development task (planning, implementing, fixing a bug, reviewing, refactoring) to follow the Research, Spec, Plan, Build and Verify workflow, with backpressure (when to stop), load limits, quality gates and performance rules.
---

# Lastro: work standard for AI agents

> How to use: this is the BASE work standard, valid for any software project.
> The project's AGENTS.md/CLAUDE.md adds stack, commands and domain, and PREVAILS in case of conflict with this one.
> Template for the project's AGENTS.md: [template-AGENTS.md](template-AGENTS.md).
> Roles per model (Fable/Opus/Sonnet/Haiku): see [model-roles.md](model-roles.md). Not repeated here.

## 1. Workflow
Order: Research, Spec, Protect, Plan, Build, Verify, Deliver, Learn.
1. **Research** (read-only, no editing): map the current flow, files, tests and risks. Large research goes to the
   `researcher` subagent. Then explain what was understood and the assumptions and WAIT for confirmation.
2. **Spec**: the human approves. Testable criteria (EARS or Given-When-Then) with concrete values. Each criterion becomes a test.
   One question at a time, with a recommendation. Always cover: errors and messages, edges (empty, null, limit, duplicates),
   permissions per profile, concurrency, behavior that must stay the same, sensitive data and logs, integrations
   (sandbox x production, idempotency, timeout), reversible migration or feature flag, performance targets
   (p95, throughput, error) if there is a load requirement (otherwise record "no performance target"), out of scope.
3. **Protect** (existing code): characterization tests of the current behavior, green, BEFORE changing anything.
4. **Plan**: vertical slices (screen, API, database, test) in phases. Each task carries a criterion, a test and a gate. The human approves.
   Irreversible task (migration, API contract, money) is marked "ASK FIRST".
5. **Build**: new session, clean context. Test first (show it failing), minimal code, green gate, 1 commit.
6. **Verify**: whoever wrote it does NOT verify. Clean context, with executable evidence.
7. **Deliver**: small PR. The human reviews and merges. Merge and deploy by the agent only with an explicit order.
8. **Learn**: update the project memory (section 8).

Who decides: the human defines WHAT (PRD/SPEC) and approves spec, plan and PR. The AI defines HOW, implements and PROVES.

| Size | Process |
|------|---------|
| Small (up to 3 files, no new rule) | 1-paragraph inline spec, Build, Verify |
| Medium | Full workflow |
| Large (more than 8 tasks) | Full workflow + batches (section 3) |
| HIGH RISK (any size) | Full workflow + mandatory `security-auditor` + sandbox testing before production |

HIGH RISK = money/payment, permission/auth, personal or sensitive data (e.g., health, national ID numbers), database migration,
isolation between customers (if the system is multi-tenant). The project's AGENTS.md may add items.

## 2. Backpressure (when the work does NOT advance)
| Signal | What to do |
|--------|------------|
| No approved spec/plan | Do not code. Ask for approval |
| Red gate (lint, types, test, build) | Stop. Fix before continuing |
| Test does not pass after 3 attempts (different approaches) | Stop and ask the human |
| Same failure 2x in a row with the same approach | Stop and report. Change approach only with the human |
| Fix breaks another test | Stop-the-line. Report. NEVER adjust the other test |
| Bug without reproduction | Do not fix. Ask for data (user, tenant, time, steps, request/response) |
| Product decision or ambiguity that BLOCKS the task | Stop and ask. Never invent a rule |
| Irreversible action (push, deploy, destructive migration, API contract, money) | Stop. Only with an explicit order |
| Performance target missed or measured regression | Red gate: stop and fix (section 10) |
| Review rejected | Maximum 2 rounds. What remains goes up to the human |
| Context above ~40% | `/lastro:handoff` and a new session |
| Previous batch not verified | Do not start the next batch |

A doubt that does not block is NOT a stop: record it under "Pending decisions" in `.specs/STATE.md` (or in the file the
project's AGENTS.md indicates), with the option adopted, and continue with the current behavior or the most conservative option.

## 3. Load limit
| Resource | Ceiling |
|----------|---------|
| Tasks done by the orchestrating agent, without a batch (or the Executor from model-roles.md, when there is one) | Up to 8 |
| Subagent batch | 6 to 7 tasks (whole phases) |
| Batches per feature | Up to 3, in sequence |
| Subagents alive at the same time | Up to 3: during build, 2 executing + 1 reviewing; during review or mapping (read-only), up to 3 |
| `/lastro:review`, `/lastro:map-project` and similar | Respect the ceiling: rounds of at most 3 subagents, never all at once |
| Subagent per task | Never |
| Subagent creates subagent | Never |
| Two subagents on the same files | Never |
| Parallel test processes | ~8. No generic `pkill` |
| PR | ~300 lines. Above that, split |
| File | One responsibility; up to ~1000 lines is safe |
| AGENTS.md / skill / handoff | 200 / 500 / 25 lines |
| Session | One task per session |
| Context | Safe up to ~40%; above 60% quality drops |
| Large research or reading | Goes to a subagent; only the summary comes back |

## 4. Gates and Definition of Done
Standard gate per task: lint, types, tests and build. The real commands live in the project's AGENTS.md/CLAUDE.md;
if they do not exist, write "NOT FOUND" and ask.
Done only exists with evidence: command, output and exit code. "Looks right" is not done.
- [ ] Spec approved by the human and saved in the repository
- [ ] Every criterion has a test that would fail if the criterion were false
- [ ] No existing test was changed or deleted to make it pass
- [ ] Lint, types, tests and build green, with the output shown
- [ ] Screen validated in the browser, with a screenshot, when there is an interface
- [ ] Spec performance targets measured, with before x after numbers (when there are any)
- [ ] `verifier` APPROVED and Critical/Required findings closed
- [ ] Nothing outside the spec scope was touched
- [ ] Small PR, reviewed by the human
- [ ] STATE.md, ROADMAP.md and lessons updated

## 5. Tests
- The test comes from the acceptance criterion, before the code: RED (show it failing), GREEN (minimum), REFACTOR.
- Write the test from the spec, never by reading the implementation.
- Bug: first a test that reproduces it. The test stays in the suite as a regression.
- Existing code without tests: characterization before any change (pins what it does TODAY, right or wrong).
- Right level: pure logic in unit; crosses a boundary (database, API) in integration; critical flow in E2E.
- Always cover: happy path, empty or null, limit, external error, user without permission, another customer/tenant (if multi-tenant).
- A test that only mirrors the implementation, or an assertion looser than the criterion, counts as a failure.
- A test that looks wrong: stop and report. Do not change it.

## 6. Prohibitions
- NEVER change or delete an existing test to make it pass.
- NEVER `@ts-ignore`, `any`, empty `catch {}`, `skip` or equivalent to silence an error.
- NEVER commit a secret, `.env` or API key. Secrets stay out of code, logs and git.
- NEVER `git push`, `push --force`, merge, deploy, destructive migration or delete data without an explicit order from the human.
- NEVER invent an API, rule, data or result. If you did not find it, write "NOT FOUND" and where you looked.
- NEVER refactor neighboring code. Touch only what the task asks for and follow the existing pattern.
- NEVER create a new abstraction, layer or dependency without telling and without approval.
- NEVER dump whole files into the context. Cite `file:line`.
- NEVER assume silently. State the assumptions before implementing ("I am assuming X, Y, Z").
- NEVER write to AGENTS.md, docs/ or skills without the human's ok. STATE.md (handoff, pending decisions) is free.

## 7. Git
- One branch per change (`feat/<name>` or `fix/<name>`). Parallel work: `git worktree`.
- Atomic commit per task, format `type(scope): description` (feat, fix, refactor, test, docs, chore).
- A commit per task is allowed inside an approved build. Outside it, only with the human's ok.
- `git add` file by file. Never `git add -A` or `git add .`.
- Small PR, title in conventional commits, with what changed, how to test, risks, rollback (HIGH RISK),
  spec link and criteria checklist.

## 8. Memory and context
- The chat does not survive a new session or compaction. The file does: `.specs/STATE.md`.
- At start: read AGENTS.md, `.specs/STATE.md` and `.specs/ROADMAP.md`; run `git status` and `git log --oneline -10`.
  If they diverge from the note, git wins.
- A hard-to-reverse decision becomes AD-NNN in STATE.md, with the reason and who approved. ADR in `docs/adr/` when it is structural.
- The "Lessons learned" section lives in the PROJECT's AGENTS.md (see the template), not in this standard.
- `/lastro:learn` when the AI erred for lack of context. A short, always-valid rule goes to AGENTS.md;
  detail of one area goes to `docs/<area>.md`; a procedure with steps becomes a skill.
- A lesson repeated twice becomes a rule. If the lesson already exists, reinforce it instead of duplicating.

## 9. Subagents and commands
Subagents (provided by this plugin; the project may have its own versions in `.claude/agents/`):
- `researcher`: read-only. Short code map with `file:line`, before planning.
- `implementer`: executes ONE approved batch (6 to 7 tasks), with a test and a commit per task.
- `verifier`: independent. Proves each criterion with a command and tries to break the tests. APPROVED or REJECTED.
- `code-reviewer`: 5 axes (correctness, readability, architecture, security, performance) and scope; on the performance axis, uses the section 10 checklist.
- `test-engineer`: tests from the spec, characterization of existing code, coverage gaps.
- `security-auditor`: input, authN/authZ, isolation between customers, secrets, sensitive data, dependencies, integrations.
- `debugger`: Reproduce, Locate, Reduce, Fix, Protect. Never fixes without a failing test.

Plugin commands:
- `/lastro:start`: opens the session, loads context, routes the request. `/lastro:new-app`: project from scratch (PRD, foundation, roadmap, cycles).
- `/lastro:change`: feature or adjustment in an existing project. `/lastro:bug`: fix with reproduction. `/lastro:review`: independent review.
- `/lastro:handoff`: saves the state to STATE.md. `/lastro:learn`: an error becomes permanent context.
- `/lastro:map-project`: generates AGENTS.md and docs/.

External skills (e.g., `tlc-spec-lean`, `tlc-implement`, `tlc-prd`, `create-adr`, `test-driven-development`) are OPTIONAL:
if installed, use them; otherwise follow the steps described in the commands and agents themselves.

Autonomous loop only with 4 YES: good harness (PRs with almost no fixes), fast tests, clear stop, enough backlog.
Stop and call the human: test not passing after 3 attempts, product decision not covered, irreversible action, end of the roadmap.

## 10. Performance and an optimized system
Section 2 is backpressure for the agent's WORK; this section covers the SYSTEM it builds.

### Measure before changing (golden rule)
- Premature optimization is prohibited: micro-optimization, cache, parallelism or rewrites only with a measurement that points to the
  bottleneck. Exception: the defects in the checklist below (N+1, unbounded list, call without timeout) are avoided from the start.
- Profiler before guesswork. One change at a time. Simple and correct code first.
- Before x after numbers in the PR (same machine, same scenario). A gain that is not measured does not go in.

### Load test as a sensor
- Mandatory only when the spec has a performance target or the human asks. Without a target, do not run load or block the gate.
- Reproducible scenario (e.g., k6, Locust) versioned in the repository.
- Targets in percentiles (p95/p99), throughput and error rate, checked as a numeric gate. Never use the average as a target.
- A regression fails as a red test only above the spec's tolerance (e.g., p95 worsened by more than 10%), on the same
  machine and scenario, confirmed in a new round.
- Run with limited resources: 1.5 CPU and 3 GB (e.g., `docker run --cpus=1.5 --memory=3g`), so the bottleneck shows up
  early and the result is comparable. The limit applies to the application; the load generator runs outside it and alone.
- Data with a volume similar to production, otherwise a missing index does not show up.
- Warm up before measuring; repeat and look at the variation. Soak (long test) for leaks, only if the spec asks.
- Never run load against production or against a third-party API (payment, email, tax), even in a sandbox:
  use a stub/mock. Exception only with an explicit order.

### Baseline and elimination
1. Endpoint returning a constant: measures the ceiling of the framework and the infra.
2. Put the real code back line by line (or block by block), measuring at each step.
3. The step that drops the number is the bottleneck: optimize only it and measure again.
Throwaway experiment: local branch, never committed nor in a shared environment; revert and record only the numbers.

### Backpressure and flow control
- Queue, pool and buffer always with a limit.
- Saturated: refuse explicitly (429/503 with `Retry-After`) instead of accumulating memory and latency.
- Timeout on every external and database call.
- Retry only on idempotent operations, with exponential backoff, jitter and an attempt limit. Respect `Retry-After`;
  retry in one layer only.
- Circuit breaker, per-customer rate limit and graceful degradation: when the spec asks or measurement justifies it.
  A new dependency or layer follows section 6 (approval).

### Patterns that cost the most (reviewer checklist)
- N+1 query and query without an index (check the query plan, e.g., EXPLAIN).
- List without pagination or without a limit; fetching a column/field that is not used.
- Large payload and bundle (compress, split, load on demand).
- Heavy work inside the request instead of a queue/job.
- Cache without an invalidation rule and TTL; connection without a pool.
- Blocking I/O in an async path.
- Excessive logging or serialization on the hot path; allocation inside a hot loop.

### Observability
- Structured log with a correlation id, without sensitive data or secrets; trace across services.
- Latency, throughput, error and saturation metrics (CPU, memory, queue, pool).
- A production metric confirms the gain measured in the PR and detects a regression the test did not catch.
