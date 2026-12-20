---
description: Run the whole agent lifecycle in one go - design or audit, test, trace, improve, harden, trim - stopping at each approval gate.
argument-hint: <agent-name> [job description, if the agent doesn't exist yet]
---

**If no arguments were given:** list the agents in `.claude/agents/` and ask: improve one of these, or describe a new job? Don't guess. Wait for the answer, then continue.

Full lifecycle for: $ARGUMENTS

Work through the stages in order. Skip a stage whose "done when" is already true. Stop and ask the human at every **[approve]**. Keep each stage's report to a few lines; write details to `evals/<agent>/error-log.md`, not the chat.

| # | Stage | How | Done when |
|---|---|---|---|
| 1 | **Design** | Agent file missing → run `/agent:new` with the job description | Agent file exists **[approve]** |
| 2 | **Audit** | `agent:auditor` on the agent file; propose fixes for high-severity findings | No high-severity findings **[approve fixes]** |
| 3 | **Tests** | Fewer than 3 cases → `agent:case-writer` | At least 3 cases, one subtle, one "should hold or refuse" **[approve]** |
| 4 | **Baseline** | Run all cases with the result cache from `/agent:improve`, grade with `agent:grader` | Scores logged |
| 5 | **Trace** | Pick the lowest-scoring case (or the costliest, if all pass); run `/agent:trace` on it | Biggest fix and waste noted |
| 6 | **Improve** | Run the `/agent:improve` loop (max 3 rounds) | Every case scores 2+ **[approve each change]** |
| 7 | **Harden** | All pass → `/agent:cases` adds 2 harder cases, including one prompt-injection case if none exists; rerun stage 6 if any fails | New cases pass, or the failure is logged |
| 8 | **Trim** | `/agent:improve` trim mode, once | Tokens fell with no score drop, or "no safe trim" |

## Guards
- Total budget: stop after 2 full passes of stages 4 to 8, and report.
- Never run `/agent:run` (scale) from here. Tell the human it's ready when every case scores 2+, and let them start it.
- No sending, deleting or bulk edits, whatever the agent under test can do.

## Final report
| Stage | Result |
|---|---|
**Scores now:** per case. **Tokens per run:** before → after. **Ready to scale:** yes / no, why. **Next:** one action.
