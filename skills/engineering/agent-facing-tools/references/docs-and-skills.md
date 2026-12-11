# Skills and agent docs checklist

Applies the core rules to the documents that teach an agent a tool. For the prose itself, use the `writing-for-agents` skill.

## Skill

- Follows the Agent Skills format: a folder with `SKILL.md`, frontmatter `name` (up to 64 characters) and `description` (up to 1024).
- The description says what the skill does and when to use it, in the third person. It loads for every session (about 100 tokens), so every word earns its place.
- The body stays under 500 lines (about 5,000 tokens) and loads when the skill fires; `references/`, `scripts/` and `assets/` load only when the body points at them. Keep references one level deep, with a table of contents in long ones.
- Teach jobs in order, each ending on a checkable "done when" condition.
- Bundle deterministic work as scripts the agent runs rather than reads; scripts handle their own error cases and print what to do next.
- Give one default path per task; list alternatives only where the choice matters.
- One skill per package or major surface (json-render ships `skills/<package>/SKILL.md`), distributed with the tool.
- Task skills a human triggers by hand can set `disable-model-invocation: true` in Claude Code to cost no context.

## `llms.txt` and Markdown pages

- An `llms.txt` at the site root: H1 name, a blockquote summary, then H2 sections of `[title](url): when to read it` links.
- Make it a router: each line says which goal the linked file serves. Split by audience when the docs fork (UI SDK has one per framework).
- Serve a `.md` copy of every docs page (`page.md` beside `page.html`), and an "Open as Markdown" link.

## `AGENTS.md`

- A README for agents: build, test and lint commands, conventions, and pointers to deeper docs. The nearest file in the directory tree wins.
- Keep it short. Codex stops reading project docs at 32 KiB by default; everything past that is silently dropped.
- Cache only what the agent cannot discover by looking: the unwritten convention, the reason, the gotcha.

## Library-specific docs in the repo

- An `LLMS.md` or `AGENTS.md` at the repo root that names where the authoritative source and docs live (Effect: "use only this doc and `./packages`").
