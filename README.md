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

### The lifecycle
**design → audit → test → read the trace → improve → verify → scale**

### Commands (workflows)
| Command | What it does |
|---|---|
| `/agent-improver:new-agent <job>` | Designs an agent, audits it, writes 3 tests, runs a baseline |
| `/agent-improver:audit-agent <agent>` | Reviews an agent or skill file before testing |
| `/agent-improver:add-cases <agent> [n]` | Writes harder tests aimed at weak spots |
| `/agent-improver:improve-agent <agent>` | Grade → debug → one fix or trim → rerun all (max 3 rounds) |
| `/agent-improver:review-trace <agent> <case>` | Runs once with a run log; finds skipped steps and waste |
| `/agent-improver:capture-skill <task>` | Turns a repeated task or your corrections into a SKILL.md |
| `/agent-improver:parallel-run <agent> <inputs>` | Runs a tested agent on many inputs, verifies each output |

### Agents (each has one job)
| Agent | Job | Edits files? |
|---|---|---|
| `agent-architect` | Job description → draft agent file | No |
| `agent-auditor` | Reviews an agent/skill file for design problems | No |
| `case-writer` | Writes eval cases with one trap each + answer key | No |
| `eval-grader` | Scores one output against an answer key (0 to 3) | No |
| `trace-reviewer` | Reads how a run went: skipped steps, waste, risk | No |
| `failure-debugger` | Finds the root cause, writes the error log | Error log only |
| `prompt-improver` | Proposes ONE fix or ONE token trim as a diff | No |
| `output-verifier` | Independently checks one output against its sources | No |
| `skill-extractor` | Turns a repeated task into a SKILL.md | No |

### Skill
`agent-design-principles`: the rules every agent here follows (narrow job, least-privilege tools, fixed output, evals before trust, scale last).

### Templates
`templates/case-template.md` and `templates/error-log.md`.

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
