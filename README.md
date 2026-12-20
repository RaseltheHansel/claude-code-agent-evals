# agent-improver

A Claude Code plugin that improves your own agents with a test loop:

**run cases → grade → debug the root cause → propose one change → you approve → rerun every case**

Quality first, then fewer tokens. Every change is logged, and kept only if no test got worse.

## Install

```bash
claude plugin marketplace add <github-user>/agent-improver
claude plugin install agent-improver@agent-improver
```

Start a new session to load it.

## What's inside

| Part | Job |
|---|---|
| `/agent-improver:improve-agent <agent>` | Runs the whole loop (max 3 rounds) |
| `eval-grader` agent | Scores one output against one answer key (0 to 3) |
| `failure-debugger` agent | Finds which instruction failed and writes the error log |
| `prompt-improver` agent | Proposes ONE fix, or ONE token trim, as a diff |
| `templates/` | A case template and an empty error log |

## Set up a repo

```
your-repo/
  .claude/agents/<agent>.md        the agent to improve
  evals/<agent>/case-01-....md     prompt, then "## Answer key", then scoring
  evals/<agent>/error-log.md       copy from templates/
```

Then run `/agent-improver:improve-agent <agent>`.

## Rules the loop follows
- The agent under test never sees the answer key.
- One change per round, then every case reruns (catches regressions).
- A human approves every edit to an agent file.
- No overfitting: fixes must be general rules, not copies of a test's details.
- Safety rules are never trimmed.
- Token trims are kept only if every score holds and total tokens drop.
