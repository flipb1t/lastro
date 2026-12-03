---
description: Fixes a bug — reproduces with a failing test, finds the root cause, makes the minimal fix, protects against regression
argument-hint: <bug description + user/tenant/date/steps/request-response>
---
Bug: $ARGUMENTS

Use the `debugger` subagent (if the `debugging-and-error-recovery` skill is installed, use it too):
1. REPRODUCE — write a FAILING test that shows the bug. If data is missing to reproduce (user, tenant/customer,
   time, steps, request/response), STOP and ask me. Do not guess.
2. LOCATE — follow the data to where it goes wrong (logs, `git log -p`, `git bisect` if it is a regression).
   Show the failing test and the likely cause; WAIT for my ok.
3. FIX — root cause, smallest possible change, no refactoring of the surroundings.
4. PROTECT — the step 1 test passes and stays in the suite. Run the whole suite + lint + typecheck + build.
5. Show me: root cause (file:line), test, summarized diff, risks. After my ok, commit `fix(<module>): <description>`.
Then run `/lastro:review` (`verifier` + the project's domain agent, if one exists in `.claude/agents/`, at minimum).
