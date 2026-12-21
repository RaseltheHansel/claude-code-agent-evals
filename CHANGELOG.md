# Changelog

Update with:
```bash
claude plugin marketplace update mega-cooking-agents && claude plugin update agent@mega-cooking-agents
```

## 0.7.1
- Repo renamed back to `mega-cooking-agents`. Old links redirect. Install: `claude plugin marketplace add RaseltheHansel/mega-cooking-agents`

## 0.7.0
Fixes from the demo run, plus speed.
- **Fix:** the improver can list files (Glob) and gets exact case paths, so it checks its change against every case.
- **Fix:** each run's token count is saved in the cache, so trim mode can compare before and after.
- **Fix:** after a kept change, answer keys that the change made wrong (e.g. "the 4 rules") are flagged and updated on approval.
- **Cheaper:** cases run on the real agent (its own subagent type), not a general-purpose wrapper.
- **Faster:** all runs launch at once; each is graded the moment it finishes; after a fix the failing case reruns first and the round stops early if it didn't improve; `/agent:allwork` skips the trace step when nothing failed.
- **More reliable:** optional `evals/<agent>/checks.sh` for countable rules (code, not AI guesses); flaky cases run 3 times, lowest score kept.

## 0.6.0
- Added a real demo: `examples/commit-checker`. Baseline, debug, one fix, rerun. Case 02 went from 0/3 to 2/3 with no regressions.

## 0.5.3
- GitHub repo renamed to `claude-code-agent-evals` so it's easier to find. The name stays Mega Cooking Agents, the marketplace stays `mega-cooking-agents`, commands stay `/agent:...`.
- Already installed? `claude plugin marketplace remove mega-cooking-agents && claude plugin marketplace add RaseltheHansel/mega-cooking-agents && claude plugin install agent@mega-cooking-agents`

## 0.5.2
- "Mega Cooking Agents" now shows in the `/plugin` menu and README tagline.

## 0.5.1
- Removed `/agent:workall`. Use `/agent:allwork`.

## 0.5.0
- Renamed the repo and marketplace to `mega-cooking-agents`. Commands stay `/agent:...`.
- Already installed? Remove the old marketplace and add the new one:
  `claude plugin marketplace remove agent-kit && claude plugin marketplace add RaseltheHansel/mega-cooking-agents && claude plugin install agent@mega-cooking-agents`

## 0.4.1
- Result cache key now includes the model, so switching models (e.g. Opus to Sonnet) reruns cases instead of reusing old results.
- `/agent:improve` results table shows which model each score came from.

## 0.4.0
- `/agent:allwork` with no arguments picks its own target: the weakest existing agent, or the most useful new agent for the repo.
- One progress line per stage, e.g. `[3/8] Tests · wrote 3 cases · approve?`
- New `/agent:workall`, same as `/agent:allwork`.

## 0.3.2
- Fix: no `/agent:` commands loaded on macOS. `commands/skill.md` was read as a `SKILL.md`. Renamed `/agent:skill` to `/agent:capture`.

## 0.3.1
- Every command asks for what it needs when run with no arguments, instead of guessing.

## 0.3.0
- Renamed to `agent-kit`; commands are now short: `/agent:<name>`.
- New `/agent:allwork`: full lifecycle (Design → Audit → Tests → Baseline → Trace → Improve → Harden → Trim) with approval gates.
- Result cache: unchanged cases are not rerun. Uncached cases run in parallel.
- Word budgets on every agent's output; grader, tracer and auditor run on Sonnet; shorter descriptions.
- MIT license.

## 0.2.0
- Added architect, auditor, case-writer, tracer, verifier and skill-writer agents, plus the design principles skill.

## 0.1.0
- First version: grade, debug, improve loop with an error log.
