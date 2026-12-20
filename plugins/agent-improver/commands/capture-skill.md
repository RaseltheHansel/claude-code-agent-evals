---
description: Turn a repeated task, playbook or set of corrections into a reusable skill (SKILL.md).
argument-hint: <task> [paths to source docs]
---

Capture a skill for: $ARGUMENTS

1. Gather sources: the paths given, plus any corrections the human made in this conversation about this task.
2. Launch `agent-improver:skill-extractor` with the task and sources.
3. Launch `agent-improver:agent-auditor` on the draft skill (skill checks only: clear when-to-use, specific rules, examples, gotchas, length).
4. Show the human the skill, where each rule came from, and the audit. Ask where to save it: this repo (`.claude/skills/<name>/SKILL.md`) or everywhere (`~/.claude/skills/<name>/SKILL.md`).
5. On approval, write it. Suggest the agents that should load it.
