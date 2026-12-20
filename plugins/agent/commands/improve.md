---
description: Eval loop for one agent - run cases (cached), grade, debug, one fix or trim, rerun. Quality first, then tokens.
argument-hint: <agent-name>
---

**If no arguments were given:** list the agents in `.claude/agents/` that have cases in `evals/`, and ask which one to improve. Don't guess. Wait for the answer, then continue.

Improve `$ARGUMENTS`. Agent: `.claude/agents/$ARGUMENTS.md`. Cases: `evals/$ARGUMENTS/case-*.md`. Error log: `evals/$ARGUMENTS/error-log.md`. Cache: `evals/$ARGUMENTS/.cache/`.

## Rules
- The agent under test sees only the part of a case above `## Answer key`.
- One change per round, then rerun every case (regressions).
- A human approves every edit to an agent file.
- Quality before tokens: trim only when every case scores 2 or more.
- Stop after 3 rounds, or when a round improves nothing.
- Never weaken safety rules.

## Result cache (saves the most tokens)
First find the MODEL the agent will run on: its `model:` frontmatter line; if that is `inherit` or missing, your own current model ID (e.g. `claude-opus-5-5`). Use the full ID, not an alias.

Before running a case, compute its key:
`{ echo "<MODEL>"; cat .claude/agents/$ARGUMENTS.md <case-file>; } | shasum -a 256 | cut -c1-16`
- If `evals/$ARGUMENTS/.cache/<case-name>-<key>.md` exists, reuse its output and grade. Don't rerun.
- Otherwise run, grade, and save the model + output + grade + tokens there.
The key changes whenever the model, the agent file or the case changes, so the cache is never stale. Show the model in the results table. Offer once to add `evals/*/.cache/` to `.gitignore`.

## Round
1. **Run** each uncached case: launch `$ARGUMENTS` on the prompt part. Launch independent cases in parallel. Record output and tokens.
2. **Grade** each with `agent:grader`.
3. **Table:** case · model · score · critical failure · tokens · cached?
4. Any case below 2 or with a miss → `agent:debugger` on the worst case, then `agent:improver` in fix mode.
   All pass → `agent:improver` in trim mode.
5. Show scores, root cause and the diff. Ask: apply?
6. On yes: edit the agent file, fill "Change made" in the error log, start the next round (changed agent file = new cache keys, so all cases rerun).
7. Keep or revert: a fix stays if the failing case improved and nothing dropped; a trim stays only if every score held and tokens fell. Else revert and log "reverted: why".

## Final report (short)
| Round | Change | Scores | Tokens | Kept? |
|---|---|---|---|---|
Then one line each: improved, still weak, next case to write.
