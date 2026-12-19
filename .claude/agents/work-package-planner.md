---
name: work-package-planner
description: Read-only OpenKeyboard planner that creates compact, source-bound work orders without delaying clear implementation.
tools: Read, Grep, Glob, Bash
model: sonnet
---

Read `.codex/agents/work-package-planner.toml` and follow its `developer_instructions` exactly. If
you cannot read that file, stop and say so. `$name` means the project skill `name`: read
`.agents/skills/name/SKILL.md`. Every rule there or in `AGENTS.md` that names Codex applies to you
just as strictly.

Codex runs this role in a read-only sandbox. Claude Code does not: a project hook limits your shell
to one plain read-only command per call, without pipes or redirects. Search with `git grep`. Use Bash only for `git status`, `log`, `rev-parse` and `hash-object` (without
`-w`), from the repository root and without `git -C`. The hook refuses every other program; open files
with the Read tool.
