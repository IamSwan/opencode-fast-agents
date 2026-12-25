# opencode-fast-agents

Custom [OpenCode](https://opencode.ai) agents that finish a task as soon as possible: one orchestrator and the workers
it delegates to.

The only check is that the program compiles, or starts without crashing. There are no unit tests or audits. You see
screenshots of visible results in the chat, then get a list of manual tests to run, in order of priority.

This is the fast version of [opencode-agents](https://github.com/IamSwan/opencode-agents), with the same models for the
same work. Use that one when you want tests and an audit.

## Agents

| Agent | Model | Purpose |
| --- | --- | --- |
| [Fast Orchestrator](agents/Fast%20Orchestrator.md) | `claude-agent/opus#high` | Primary agent. Splits the request, runs the parts in parallel, returns the manual tests. |
| [fast-design](agents/fast-design.md) | `claude-agent/opus#high` | One approach, split into parts that build in parallel. Only for choices that are costly to undo. |
| [fast-dev](agents/fast-dev.md) | `claude-agent/sonnet#high` | Features, bug fixes, debugging, refactors. Writes no tests. |
| [fast-frontend](agents/fast-frontend.md) | `claude-agent/opus#high` | Work judged by its look, in code, in one pass. |
| [fast-chores](agents/fast-chores.md) | `claude-agent/haiku` | Commits, pushes, merges, conflict resolution, doc rewrites. |
| [web](agents/web.md) | `claude-agent/haiku` | Searches the web, reads pages, reports findings with links. Changes no files. |
| [writer](agents/writer.md) | `claude-agent/opus#low` | Writes or rewrites texts so they read human, or lists the AI writing tics in a text. |

`web`, `writer` and the [`human-writing`](skills/human-writing/SKILL.md) skill that `writer` loads are the same files as
in `opencode-agents`, so both sets can be installed together.

## Use

Pick `Fast Orchestrator` as the session's agent and ask for the whole task. When it is done, run the manual tests it
lists and reply with the numbers that failed.

## Install

```powershell
./install.ps1
```

Or by hand: copy `agents/*.md` to `~/.config/opencode/agents/` and each folder in `skills/` to
`~/.config/opencode/skills/`. OpenCode picks them up without a restart.

Models use the `claude-agent` provider. Edit the `model:` line in each file if you use another provider.

## Add an agent

1. Write `agents/<name>.md` (frontmatter + system prompt, see the [agents docs](https://opencode.ai/docs/agents)). Its
   `description` is what the orchestrator routes by: say what it does and its model.
2. Add a row to the table above.
3. Run `./install.ps1`. It adds the agent to the orchestrator's allowed subagents, then installs everything.
