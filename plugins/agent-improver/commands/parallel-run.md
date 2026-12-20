---
description: Run a tested agent on many inputs in parallel, verify every output, and return one summary for human review.
argument-hint: <agent-name> <file with one input per line or per section>
---

Parallel run: $ARGUMENTS

## Gate (stop if any fails)
1. `evals/<agent>/error-log.md` exists and the latest score for every case is 2 or more. Otherwise stop and suggest `/agent-improver:improve-agent <agent>`.
2. The agent has no send, delete or bulk-edit tools, or the human confirms that every such action still needs their approval.
3. Count the inputs. Above 10, tell the human the count and ask before starting.

## Run
4. Launch the agent on each input in parallel batches of up to 5.
5. Launch `agent-improver:output-verifier` on each output.

## Report
| # | Input | Agent verdict / summary | Verifier (PASS / CHECK / FAIL) | Items to check |
|---|---|---|---|---|
- Totals: PASS / CHECK / FAIL.
- FAIL rate above 10%: stop using the agent at scale, add the failures as new eval cases (`/agent-improver:add-cases`) and rerun the improve loop.
- Nothing is sent or written anywhere. The human acts on the results.
