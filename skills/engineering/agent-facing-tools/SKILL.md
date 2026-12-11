---
name: agent-facing-tools
description: >-
  Agent-facing tool design: CLIs, MCP servers, library and UI APIs, skills and
  agent docs (llms.txt, AGENTS.md) that coding agents call or read. Use when
  building, reviewing or retrofitting any interface whose user is an agent.
---
# Agent-facing tools

Design the tool so an agent reaches the right result in the fewest calls, the fewest tokens, and without a human stepping in. The agent is the user: it reads text, branches on fields, retries on errors, and pays for every byte it sees. These rules hold in any language or stack; the evidence behind each is in [references/research.md](references/research.md).

## 1. Name the surfaces and the job

From the request and the project, list each **surface** the agent will touch, and read its reference before designing it:

| Surface | Reference |
| --- | --- |
| Command-line tool | [references/cli.md](references/cli.md) |
| MCP server or tool API | [references/mcp.md](references/mcp.md) |
| Library, SDK or app UI an agent drives | [references/library-and-ui.md](references/library-and-ui.md) |
| Skill, `llms.txt`, `AGENTS.md`, package docs | [references/docs-and-skills.md](references/docs-and-skills.md) |

Write down the three to five **jobs** an agent will hire the tool for, as tasks a user would type ("triage failing CI", not "GET /runs"). Jobs, not endpoints, decide the interface.

Done when every surface has its reference read and every job is written as a user task.

## 2. Choose the channel

- **CLI plus a skill** for coding agents with a shell: cheapest in context, since nothing loads until called.
- **MCP** when the tool keeps state across calls, needs rich introspection, or the agent has no shell.
- **A typed code API** when the agent will chain many calls or filter large data: agents write code more reliably than they make long chains of tool calls, and filtering in code keeps bulk data out of context.

Most tools ship one core with thin adapters: a library, a CLI over it, a skill that teaches the CLI. Say which channel each job uses and why.

## 3. Apply the core rules

Every surface gets all of these. Check each against the design:

1. **Workflow-shaped.** One call per job where possible; fold the common multi-step chain into one command or tool. Fewer, distinct tools beat many overlapping ones.
2. **Constrained output.** When the agent produces something (a spec, a message, a config), give it a catalog or schema of allowed parts, generate its instructions from that same schema, and validate the result before acting on it.
3. **Structured, small results.** Machine-readable output with stable field names a person would use; names over opaque IDs; pagination, filters and truncation that say how to narrow the next request.
4. **Actionable errors.** A stable reason code to branch on, a plain sentence of what went wrong, and the exact next command or argument that fixes it. Tool failures come back as results the agent can read, not crashes.
5. **Unattended.** Runs to completion without prompts; blocks with a timeout instead of making the agent poll; retries are safe (idempotency keys, concurrency guards).
6. **Scoped and reviewable.** Least-privilege credentials, a mark or approval hook on destructive actions, and a validate-then-apply path (plan file, preview, check mode) for anything hard to undo.
7. **Self-describing.** Help text, schemas and field lists come from the tool itself, so the docs cannot drift from the behaviour.
8. **Docs where the agent already looks.** Version-matched docs shipped with the package, a skill or `AGENTS.md` pointer, and readable source the agent may grep.

Done when every rule is marked met, deliberately skipped with a one-line reason, or not applicable to this surface.

## 4. Prove it with an agent

Run a fresh agent session on each job from step 1, with only the tool and its docs. Record tool calls, tokens, errors hit and whether the job finished correctly. Where it stalled, change the tool (a clearer error, a merged command, a sharper description) before adding prose. Keep the job list and numbers beside the tool so the next change can be measured against them.

Done when every job finishes in a fresh session and the numbers are recorded.

For the wording of the skill, description or `AGENTS.md` itself, use the `writing-for-agents` skill.
