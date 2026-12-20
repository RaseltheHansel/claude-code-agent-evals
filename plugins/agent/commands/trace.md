---
description: Run an agent once with a run log, then review HOW it worked - skipped steps, waste, risk.
argument-hint: <agent-name> <case file or task>
---

**If no arguments were given:** list the agents in `.claude/agents/`, ask which one, then list its cases in `evals/<agent>/` and ask which case or task. Don't guess. Wait for the answer, then continue.

Trace review for: $ARGUMENTS

1. Run the agent on the given case (prompt section only) or task. Add to its instructions: "At the end, add a **Run log**: every tool call in order, with tool, input, one-line result and why you made it."
2. If it was a case file, grade the output with `agent:grader`.
3. Launch `agent:tracer` with the agent file, the output (with run log) and the grade.
4. Show the findings, the biggest single fix and the estimated tokens wasted.
5. Offer to pass the biggest fix to `agent:improver` (fix mode for a quality problem, trim mode for waste), then continue with `/agent:improve`.
