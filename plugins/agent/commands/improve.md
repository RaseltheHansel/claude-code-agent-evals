---
description: Eval loop for one agent - run cases (cached, parallel), grade, debug, one fix or trim, rerun. Quality first, then tokens.
argument-hint: <agent-name>
---

**If no arguments were given:** list the agents in `.claude/agents/` that have cases in `evals/`, and ask which one to improve. Don't guess. Wait for the answer, then continue.

Improve `$ARGUMENTS`. Agent: `.claude/agents/$ARGUMENTS.md`. Cases: `evals/$ARGUMENTS/case-*.md`. Error log: `evals/$ARGUMENTS/error-log.md`. Cache: `evals/$ARGUMENTS/.cache/`. Optional checks: `evals/$ARGUMENTS/checks.sh`.

## Rules
- The agent under test sees only the part of a case above `## Answer key`.
- One change per round, then rerun every case (regressions).
- A human approves every edit to an agent file or an answer key.
- Quality before tokens: trim only when every case scores 2 or more.
- Stop after 3 rounds, or when a round improves nothing.
- Never weaken safety rules.

## Result cache
First find the MODEL the agent will run on: its `model:` frontmatter line; if that is `inherit` or missing, your own current model ID (e.g. `claude-opus-5-5`). Use the full ID, not an alias.

Key per case: `{ echo "<MODEL>"; cat .claude/agents/$ARGUMENTS.md <case-file>; } | shasum -a 256 | cut -c1-16`
- If `evals/$ARGUMENTS/.cache/<case-name>-<key>.md` exists, reuse its output and grade. Don't rerun.
- Otherwise run, grade, and save it there with: model, output, grade, **tokens** (the subagent token count reported when the run finishes).
Offer once to add `evals/*/.cache/` to `.gitignore`.

## Speed
- **Run the real agent:** launch it as subagent type `$ARGUMENTS`. Only if that type isn't loaded (e.g. the agent was created in this session), fall back to a general-purpose subagent given the agent file's body plus the case prompt, and say so.
- **One message, all runs:** launch every uncached case at once.
- **Pipeline:** the moment a run finishes, launch its grader. Don't wait for the other runs.
- **Fast fail after a fix:** rerun the case that failed first. If it didn't improve, revert right away and skip the other reruns. If it improved, rerun the rest in parallel to check for regressions.

## Deterministic checks
If `evals/$ARGUMENTS/checks.sh` exists, run `bash evals/$ARGUMENTS/checks.sh <output-file>` on each output and give the result to the grader. Use code, not judgement, for anything countable (length, format, required fields). If a case keeps failing on something countable and no checks file exists, suggest one (a few `grep`/`awk` lines).

## Round
1. **Run** uncached cases (see Speed).
2. **Grade** each with `agent:grader`: give it the case path, the output and any checks result.
3. **Table:** case · model · score · critical failure · tokens · cached?
4. Any case below 2 or with a miss → `agent:debugger` on the worst case, then `agent:improver` in fix mode.
   All pass → `agent:improver` in trim mode.
   Always give the improver exact paths: the agent file, the error log and every case file. It should read only the prompt parts of the cases.
5. Show scores, root cause and the diff. Ask: apply?
6. On yes: edit the agent file, fill "Change made" in the error log, rerun (fast fail first).
7. Keep or revert: a fix stays if the failing case improved and nothing dropped; a trim stays only if every score held and tokens fell. Else revert and log "reverted: why".
8. **Stale keys:** after a kept change, scan every answer key for text the change made wrong (e.g. "the 4 rules" when there are now 5). Propose the edits; apply on approval. Cached results for those cases become invalid automatically.

## Flaky cases
If a case's score changes between rounds while the agent text that matters for it didn't, run it 3 times and use the lowest score. Log "flaky" in the error log.

## Final report (short)
| Round | Change | Scores | Tokens | Kept? |
|---|---|---|---|---|
Then one line each: improved, still weak, next case to write.
