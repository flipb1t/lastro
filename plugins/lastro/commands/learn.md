---
description: Turns an error/correction from this session into permanent context (AGENTS.md, docs/ or skill)
argument-hint: [what the AI got wrong and what is right]
---
Something was corrected in this session because of missing context: $ARGUMENTS (if empty, identify in the conversation what I corrected).

1. Write the rule in 1-2 lines, imperative, with a real path/file example.
2. Decide where it lives:
   - rule that always applies and is short → the project's `AGENTS.md`, "Lessons learned" section (keep the file < 200 lines)
   - detail of one area (database, API, frontend, tests, integration) → the matching `docs/<area>.md`
   - repetitive procedure with steps (e.g., generating test data, creating a new module) → propose a skill
3. Show the proposed diff and write it only after my ok.
4. If the same lesson already exists, reinforce/clarify it instead of duplicating.
