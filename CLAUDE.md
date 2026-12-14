@AGENTS.md

## Claude Code

`AGENTS.md` is the policy for Claude Code as it is for Codex. This section maps Codex names to
Claude Code ones. It relaxes nothing and grants no authority. If it ever reads as looser than
`AGENTS.md`, follow `AGENTS.md`.

### Restrictions

Every restriction that names Codex applies to Claude just as strictly, here and in every document
or skill that `AGENTS.md` routes you to.

- **Physical devices: banned until the user explicitly asks.** Do not enumerate, inspect, connect
  to, install on, launch on, sign for, test on, or capture from a physical device by any route:
  shell commands, Xcode MCP tools, computer use, or the iOS Simulator tool. A tool being available,
  or a permission mode that would let the call through, grants nothing.
- **Simulators:** Claude's simulator, computer-use and Xcode tools follow the same rules as the
  repository routes. Use only a disposable Simulator that you created and recorded, by its exact
  UUID. Never let a tool pick one for you, and never attach to, boot, erase, shut down, or delete
  one you do not own.

### Skills and agents

- `$name` means the project skill `name`. `.claude/skills/<name>/SKILL.md` is a link to
  `.agents/skills/<name>/SKILL.md`; edit the file under `.agents/`.
- Claude Code does not read the skills' `agents/openai.yaml`. It marks
  `plan-openkeyboard-work-package` and `plan-openkeyboard-major-milestone` as explicit-only, so use
  them only when the user asks for a plan or `AGENTS.md` routes to them.
- `major-milestone-planner`, `work-package-planner` and `pr-reviewer` are the subagents in
  `.claude/agents/`. When `AGENTS.md` routes to one, that counts as the owner asking for it. Use
  these, not a built-in agent or review command, wherever `AGENTS.md` names them.
- Start each as a new named agent, never a fork of the current conversation. Give `pr-reviewer`
  only the neutral packet the review skill describes.
- Codex runs these three in a read-only sandbox. Claude Code does not: they have no edit tools, but
  a hook in `.claude/settings.json` limits their shell to read-only commands. It is a command
  allowlist, not a sandbox, so still record `git rev-parse HEAD` and `git status --porcelain` before
  starting one and compare afterwards. Treat any change you
  cannot account for as invalidating its result.

When `pr-reviewer` needs `./scripts/verify-runtime-proof-carry-forward.sh`, run the base branch's
copy yourself and put its output in the reviewer packet.

### Model tiers

For `docs/AGENT_MODEL_ROUTING.md`, pass `model` on the agent call:

| Tier | Codex model there | Claude Code |
|---|---|---|
| Lightweight | `gpt-6-luna` | `haiku` |
| Workhorse | `gpt-6.1-sol` | `sonnet` |
| Frontier | `gpt-6-astra` | `opus` |

Where the agent tool offers reasoning effort, use the level of the same name. `fork_turns="none"`
means a new agent, never a fork.

### Records must stay true

- The human authorization route records approval given "in the active agent task". Record it only
  for an approval the owner gave in this session for this exact head. While the validators on the
  pull request's base branch still name a Codex task, keep the pull request draft and ask.
- The routes in `docs/ADVISORY_REVIEW_WORKFLOW.md` are Codex products. Record one only if it
  actually ran. A Claude Code review does not stand in for them: never record it under a Codex
  route name.
