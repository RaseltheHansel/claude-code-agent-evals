---
description: Write harder eval cases for an agent, targeting its weak spots.
argument-hint: <agent-name> [number of cases]
---

**If no arguments were given:** list the agents in `.claude/agents/` with how many cases each has in `evals/`, and ask which one (and how many cases, default 3). Don't guess. Wait for the answer, then continue.

Add harder eval cases for: $ARGUMENTS (default 3 cases).

1. Read `.claude/agents/<agent>.md`, the existing `evals/<agent>/case-*.md` (titles and traps only) and `evals/<agent>/error-log.md`.
2. Launch `agent:case-writer` with: the agent file, the existing traps (to avoid duplicates), the weak spots from the error log, and the number of cases. Ask for at least one subtle case and, if none exists yet, one prompt-injection case.
3. Show the human the cases. On approval, save them with the next free numbers.
4. Run the agent on the new cases only (prompt section only) and grade each with `agent:grader`. Log scores.
5. Suggest `/agent:improve <agent>` if any new case scored below 2.
