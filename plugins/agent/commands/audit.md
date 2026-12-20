---
description: Review an agent or skill file for design problems before testing it.
argument-hint: <agent-name or path>
---

**If no arguments were given:** list the agents in `.claude/agents/` and ask which one to audit. Don't guess. Wait for the answer, then continue.

Audit: $ARGUMENTS

1. Resolve the file: `.claude/agents/<name>.md`, `.claude/skills/<name>/SKILL.md`, or the path given.
2. Launch `agent:auditor` on it.
3. Show the findings table and "ready to test?".
4. For each high-severity finding, offer one fix as a diff. Apply only what the human approves, and log it in `evals/<name>/error-log.md` if that exists.
