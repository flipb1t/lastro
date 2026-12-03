---
description: Saves the session state to .specs/STATE.md to continue later (use when finishing or with context > 40%)
---
Update `.specs/STATE.md` (create it from the `template-STATE.md` file of the `lastro` skill if it does not exist; load the `lastro` skill if it isn't loaded yet), **Handoff** section:
- Date, feature/branch, tasks done (with commit hashes), in progress, EXACT NEXT STEP,
  blockers/questions for me, key files to reread.
- Decisions made in this session → Decisions table (AD-NNN) with the reason.
- If a roadmap item was completed, mark it in `.specs/ROADMAP.md`.
Be brief (max. 25 lines in the Handoff). Then tell me: "You can /clear and start with /lastro:start".
