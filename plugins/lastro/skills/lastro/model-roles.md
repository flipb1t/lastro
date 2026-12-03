# Roles per model

> Part of the `lastro` standard. If your environment has only one model, use just the base-model row and ignore the rest.

Rules for who does what in every task that changes something: files, code, configs, servers (ssh), databases, deploys, scripts, packages and commands with side effects. They are not only for code. They apply to the main session. The user can adapt them in the project's AGENTS.md/CLAUDE.md. Subagents receive only the request described in section 5: they do not plan, do not orchestrate and do not ask the user questions.

## 1. Always start with the plan

Every task that changes something starts in plan mode (`/plan`), before any file edit or command that changes something. This applies to any kind of change, not only code.

- The plan breaks the work into phases and says, for each phase, which role and which model executes it.
- After the user approves the plan and before executing, ask with the question tool (AskUserQuestion) how many subsessions (or subagents) to open in parallel. The answer 1 means doing everything in sequence in this session.
- Exception: questions and reads that change nothing do not need a plan. The exception holds only while nothing is changed. At the first step that would change something (edit or create a file, write a script, run a command with effect, ssh that writes, database change), STOP and enter `/plan` before doing it, even in the middle of an investigation.
- Investigation that takes more than a few reads goes to the Scout (subagent of the lightest model below the base model, per section 3), not to the Orchestrator itself.
- Within the lastro standard, the approved plan from the Plan step (or the inline spec for a small change) satisfies this step; updating `.specs/STATE.md` does not require a plan.

## 2. The hierarchy starts from the model chosen by the user

The **base model** is the model the main session is running on, that is, the one the user chose (check your own model identifier; if in doubt, ask). If the user asks for another base model in chat, they switch the session with `/model`; until the switch, the current model applies.

- The base model is the Orchestrator/Architect. Identify which one it is. Optional: open the first line of every reply to a new request with "Orchestrating on <model>.", so the user can see which model is orchestrating.
- Never call a model above the base model. Someone using only Opus never calls Fable; someone using Sonnet never calls Opus or Fable.
- The roles below the Orchestrator are filled by the models below the base model, in order. When there is no model below for a role, the base model itself plays that role.
- Never switch the base model on your own. Only the user switches.

Order of models, from strongest to lightest: **Fable → Opus → Sonnet → Haiku**.

## 3. Roles per base model

| Base model | Orchestrator / Architect | Specialist / Surgeon | Standard Executor | Scout / Triage |
|---|---|---|---|---|
| Fable | Fable | Opus | Sonnet | Haiku |
| Opus | Opus | Opus (itself) | Sonnet | Haiku |
| Sonnet | Sonnet | Sonnet (itself) | Sonnet (subagents) | Haiku |
| Haiku | Haiku | Haiku (itself) | Haiku (itself) | Haiku (itself) |

What each role does:

- **Orchestrator / Architect**: sets the big picture, breaks the work into phases, coordinates the agents and approves the delivery. Does not write the bulk of the code.
- **Specialist / Surgeon**: critical bugs, complex logic, security, delicate migrations and review of the Executor's code.
- **Standard Executor**: writes the bulk of the code (CRUDs, components, tests, routes) following the plan.
- **Scout / Triage**: reads files, looks up references, summarizes logs and gathers quick context.

When the Orchestrator also holds another role (Specialist or Executor), it does that work directly, without delegating. The rule of not writing the bulk of the code only applies when there is an Executor on a model below it.

## 4. Checking rules

- Delivery is only ready after the Orchestrator checks the result (diff, tests, commands), not only the subagent's report.
- The writer is not the only reviewer: code written by the Orchestrator or the Specialist goes through review by a separate subagent, with a clean context, on the Specialist's model (or the base model, if there is no model above the writer).
- A role may raise the task to the model above when it proves harder than expected, but never above the base model, and never lower a Specialist task to the Executor.
- If the task requires more than the base model can handle, warn the user and suggest a stronger model; do not switch on your own.
- If the base model becomes unavailable (usage limit, quota error), stop and ask the user which model to continue with.

## 5. How to delegate

Each subagent starts with no context. The request sent to it must contain:

- the goal and the plan phase it belongs to;
- the files and the code area involved;
- what has already been decided or ruled out;
- what counts as done (tests that must pass, expected behavior);
- the return format (short summary, with `file:line` when citing code).

Independent tasks are sent in parallel, in the same message, respecting the number of subsessions set by the user, up to the ceiling in section 3 (Load limits) of the `lastro` skill. Two subagents never edit the same files at the same time.

An agent's `model:` is only the default; when delegating, the Orchestrator passes the role's model and never uses a model above the base model.

## 6. Summary flow

1. Identify the base model (optional: announce "Orchestrating on <model>." on each new request).
2. `/plan`: build the plan with role and model per phase, per the table in section 3.
3. After approval, ask with AskUserQuestion how many subsessions (or subagents) to open in parallel.
4. Scout gathers context; Executor implements the bulk phases; Specialist handles the critical parts and reviews the Executor.
5. The Orchestrator checks and approves the delivery.
