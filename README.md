# Personal skills

Skills I create and adapt for my own engineering and productivity workflows.

<p align="center">
  <a href="#install"><img alt="Install with the Skills CLI" src="https://img.shields.io/badge/Install-Skills%20CLI-C4A7E7?style=for-the-badge&amp;logo=npm&amp;labelColor=493267"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-F4C98B?style=for-the-badge&amp;labelColor=75512B"></a>
</p>

<p align="center">
  <strong><a href="#install">Install</a></strong> ·
  <a href="#skills">Skills</a> ·
  <a href="docs/contributing.md">Add a skill</a> ·
  <a href="#license">License</a>
</p>

## Install

Install one skill with the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add Today20092/skills --skill git-cleanup
```

List every skill in this repository:

```sh
npx skills add Today20092/skills --list
```

Add `--global` to install a skill for all your projects. The installer asks which agent to install for; add `-a codex` to pick Codex without the prompt.

## Skills

Agents load a skill on their own when a task matches its description. Skills marked **by name** load only when you name them, for example `/agents-md-field-study` in Claude Code or `$agents-md-field-study` in Codex.

### Agent setup and guardrails

| Skill | What it does |
| --- | --- |
| [project-tool-fit](skills/engineering/project-tool-fit/SKILL.md) | Picks and sets up the formatters, linters, type checks, tests and architecture rules that keep a project correct when agents write the code. [Guardrails by stack](skills/engineering/project-tool-fit/references/agent-guardrails.md). |
| [agent-facing-tools](skills/engineering/agent-facing-tools/SKILL.md) | Designs or reviews CLIs, MCP servers, APIs and agent docs whose user is a coding agent. |
| [agents-md-field-study](skills/engineering/agents-md-field-study/SKILL.md) | **By name.** Reviews a project's `AGENTS.md` files for missing and outdated guidance, then applies the changes you choose. |

### Optimization

| Skill | What it does |
| --- | --- |
| [ambition](skills/engineering/ambition/SKILL.md) | **By name.** Asks for a 10-100x gain on a metric, project or skill, then keeps only the gains a benchmark proves and adds checks that hold them. [Companion skills](docs/ambition.md). |

### Git

| Skill | What it does |
| --- | --- |
| [git-workflow](skills/engineering/git-workflow/SKILL.md) | Prepares task branches, pull requests and releases, and reports what is merged and deployed. |
| [git-cleanup](skills/engineering/git-cleanup/SKILL.md) | Removes finished local branches and worktrees, and reports what it removed and why. |

### Languages

| Skill | What it does |
| --- | --- |
| [astral-python](skills/engineering/astral-python/SKILL.md) | Builds and maintains Python projects with uv, Ruff and ty, with one check command for agents and CI. |
| [google-rust-guidelines](skills/engineering/google-rust-guidelines/SKILL.md) | Applies Google's Rust style guidance when writing, reviewing or designing Rust code. |

### Websites

| Skill | What it does |
| --- | --- |
| [ux-intent](skills/engineering/ux-intent/SKILL.md) | Decides where controls go, what to show or hide, labels, empty states and flow steps, so people can finish their tasks. |
| [web-design-system](skills/engineering/web-design-system/SKILL.md) | Sets up or audits color tokens, light and dark themes, theme switching and layout components, with checks that catch hard-coded colors. |
| [web-ui-accessibility](skills/engineering/web-ui-accessibility/SKILL.md) | Builds and audits web UI for WCAG 2.2 AA: contrast, links, keyboard and focus, forms, motion and free automated checks, plus reusable page sections and layouts. |
| [website-analytics](skills/engineering/website-analytics/SKILL.md) | Sets up Cloudflare Web Analytics, checks that it collects data and skips private pages, and can connect search reports. [Research](research/website-analytics-skills-2026-11-06.md). |

### Productivity

| Skill | What it does |
| --- | --- |
| [everything-search](skills/productivity/everything-search/SKILL.md) | Searches files and folders on Windows with Everything, and works with its queries, bookmarks, window and SDK. [Requirements](docs/everything-search.md). |
| [obsidian-cli](skills/productivity/obsidian-cli/SKILL.md) | Reads, searches and edits Obsidian vaults through the official `obsidian` CLI. [Requirements](docs/obsidian-cli.md). |

## Add or update a skill

Each skill has one folder at `skills/<category>/<name>/`. [The contributing guide](docs/contributing.md) covers naming, categories, supporting files and where this repository came from.

## License

The original material is [MIT licensed](LICENSE), except where a skill says otherwise. [Google Rust Guidelines](skills/engineering/google-rust-guidelines/references/sources.md) is an attributed adaptation under [CC BY 3.0](skills/engineering/google-rust-guidelines/LICENSE). The Obsidian CLI skill keeps its [original copyright notice](skills/productivity/obsidian-cli/LICENSE). Each skill keeps its own source acknowledgments.
