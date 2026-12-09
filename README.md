# agentic-verify

A skill for AI coding agents (Claude Code, Codex and others) that checks whether finished work really meets its goal.

Agents often report a task as done when it is not. Stronger instructions and checklists do not fix this; an independent checker does: one that gets the task and the result, but never the builder's own account of success. NVIDIA's applied research team reached the same finding in [Ten lessons from building NeMo Agent Experimenter](https://nvidia-nemo.github.io/Applied-Research/dev-notes/posts/2026-12-08-ten-lessons-from-building-nemo-agent-experimenter/) (lesson 6).

The skill:

1. writes a **brief** with only the task, its "done when" criteria, where the result is and how to run it, and nothing that says it works;
2. hands it to a **fresh checker**: a subagent with a clean context, a new `claude -p` / `codex exec` session, or another agent in [AI Maestro](https://getaimaestro.com);
3. acts on the **verdict** (PASS, FAIL or CANNOT CHECK, each criterion with evidence): fix and re-check, or report done with the checker's evidence.

## Install

Copy this folder to `~/.claude/skills/agentic-verify` (or your agent's skills folder). It also ships in the [AI Maestro plugin](https://github.com/23blocks-OS/ai-maestro-plugins).

## Files

- `SKILL.md`: when to use it and the three steps
- `reference/checker.md`: the checker's instructions and verdict format
- `reference/brief.md`: the brief template
- `reference/ai-maestro.md`: hand-off to a checker agent and task cards in AI Maestro
- `evals/triggers/`: trigger cases for `claude plugin eval`

## License

MIT
