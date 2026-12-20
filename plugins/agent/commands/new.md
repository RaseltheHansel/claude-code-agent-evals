---
description: Create a new agent end to end - design it, audit it, write its first tests, run a baseline.
argument-hint: <what the agent should do>
---

**If no arguments were given:** ask what job the new agent should do, in one or two sentences. Don't guess. Wait for the answer, then continue.

Create a new agent for this job: $ARGUMENTS

1. **Design:** launch `agent:architect` with the job and any relevant repo docs. Show the human the draft agent file, tool choices and open questions.
2. **Audit:** launch `agent:auditor` on the draft (pass the text). Fix every high-severity finding in the draft before going on.
3. **Approve:** ask the human to approve the agent file. On yes, write it to `.claude/agents/<name>.md`.
4. **Tests:** launch `agent:case-writer` with the agent file and the architect's "traps to test" (3 cases). Show them; on approval write them to `evals/<name>/case-01...`, and create `evals/<name>/error-log.md` from the error-log layout: `| Date | Case | Score (0 to 3) | What went wrong | Cause type + pattern | Change made |`.
5. **Baseline:** for each case, run the new agent (as a general-purpose subagent told to follow `.claude/agents/<name>.md`, since a new agent type only loads next session) on the prompt section ONLY, then grade with `agent:grader`. Log scores in the error log.
6. **Report:** scores per case, and the next step: `/agent:improve <name>` if anything scored below 2, or `/agent:cases <name>` if everything passed.

Never write files without the human's approval at steps 3 and 4.
