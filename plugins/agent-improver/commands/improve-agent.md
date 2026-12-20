---
description: Run the eval → grade → debug → improve → rerun loop on one agent, for quality first, then fewer tokens.
argument-hint: <agent-name> (e.g. email-checker)
---

Improve the agent `$ARGUMENTS` with this loop. Agent file: `.claude/agents/$ARGUMENTS.md`. Cases: `evals/$ARGUMENTS/case-*.md`. Error log: `evals/$ARGUMENTS/error-log.md`.

## Rules for the whole loop
- **Never show the answer key to the agent under test.** Give it only the part of each case file above `## Answer key`.
- **One change per round.** Then rerun EVERY case, so a fix can't silently break another case (regression).
- **A human approves every change** to an agent file. Show the diff and wait for a yes before editing.
- **Quality before tokens.** Only trim once every case scores 2 or more.
- **Stop after 3 rounds** in one run, or as soon as a round makes nothing better. Report and stop.
- **Never weaken safety rules** to raise a score or save tokens.

## Round
1. **Run:** for each case, launch `$ARGUMENTS` (as a subagent) on the prompt part only. Record its output and the token usage reported for the run.
2. **Grade:** for each output, launch `agent-improver:eval-grader` with the case path and output. Collect scores.
3. **Baseline table:** case · score · critical failure · tokens. Total tokens.
4. **If any case scored below 2, or had a miss:**
   a. Launch `agent-improver:failure-debugger` for the worst case. It writes the error log row.
   b. Launch `prompt-improver` in **fix** mode with that root cause.
5. **Else (all pass):** launch `agent-improver:prompt-improver` in **trim** mode.
6. **Show the user:** the scores, the root cause (if any) and the proposed diff. Ask: apply this change?
7. **If approved:** edit the agent file, fill the "Change made" column of the latest error-log row, then go back to step 1 (rerun all cases).
8. **Keep or revert:**
   - fix: keep if the failing case improved and no other case dropped.
   - trim: keep only if every case still scores the same AND total tokens went down.
   - otherwise revert the edit and log "reverted: [why]".

## Final report
| Round | Change | Scores (per case) | Total tokens | Kept / reverted |
|---|---|---|---|---|

Then: what improved, what's still weak, and which new test case would most likely expose the next failure.
