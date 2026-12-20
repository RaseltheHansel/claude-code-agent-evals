---
description: Write harder eval cases for an agent, targeting its weak spots.
argument-hint: <agent-name> [number of cases]
---

Add harder eval cases for: $ARGUMENTS (default 3 cases).

1. Read `.claude/agents/<agent>.md`, the existing `evals/<agent>/case-*.md` (titles and traps only) and `evals/<agent>/error-log.md`.
2. Launch `agent-improver:case-writer` with: the agent file, the existing traps (to avoid duplicates), the weak spots from the error log, and the number of cases. Ask for at least one subtle case and, if none exists yet, one prompt-injection case.
3. Show the human the cases. On approval, save them with the next free numbers.
4. Run the agent on the new cases only (prompt section only) and grade each with `agent-improver:eval-grader`. Log scores.
5. Suggest `/agent-improver:improve-agent <agent>` if any new case scored below 2.
