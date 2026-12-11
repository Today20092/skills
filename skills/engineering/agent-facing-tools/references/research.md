# What makes a good CLI, library, or skill for AI coding agents

Researched 2026-12-04 from primary sources only (official docs, repos, specs, first-party posts). Every claim links to the page it came from. Items marked **[unverified]** could not be confirmed from a primary source.

---

## (a) TL;DR checklist

**Shape of the interface**
1. **Build for workflows, not endpoints.** Fewer tools that each do one high-value job (`search_contacts`, not `list_contacts`), and fold common multi-step chains into one call. ([Anthropic, Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents))
2. **Constrain what the agent can produce.** Give it a catalog or schema of allowed parts, and validate its output against that catalog (json-render's catalog with `validate()`, Board's versioned message schemas). ([json-render README](https://github.com/vercel-labs/json-render), [Vercel Board](https://vercel.com/blog/introducing-vercel-board))
3. **Ship composable primitives with tests, not only finished widgets.** Agents can combine small tested parts into new things. ([ui-sdk.dev](https://ui-sdk.dev/))
4. **Let the agent act through your API instead of scraping pixels or DOM.** Expose state plus named actions. ui-sdk's agent bridge used 88% fewer tool calls and about 91–92% fewer tokens than browser tools on the same task. ([ui-sdk Agents](https://ui-sdk.dev/docs/agents))
5. **Prefer code and CLIs over many tool schemas when context is tight.** Models write code more reliably than they make raw tool calls, and CLIs avoid loading big schemas. ([Cloudflare Code Mode](https://blog.cloudflare.com/code-mode/), [Anthropic, Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp), [Playwright MCP README](https://github.com/microsoft/playwright-mcp))

**Output and errors**
6. **Have a `--json` mode that prints one document**, with selectable fields (`gh --json fields --jq`) and a stable schema. ([gh formatting](https://cli.github.com/manual/gh_help_formatting), [Board CLI](https://vercel.com/docs/board/cli-reference))
7. **Make errors machine-readable and actionable**: a stable `reason` code plus a `next` field listing commands that fix the problem; meaningful exit codes; plain-language hints instead of tracebacks. ([Board CLI exit codes](https://vercel.com/docs/board/cli-reference#exit-codes), [MCP tools spec](https://modelcontextprotocol.io/specification/2025-11-25/server/tools))
8. **Return high-signal fields with names a person would use**; turn UUIDs into names; offer `concise`/`detailed` response modes. ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents))
9. **Default to small output**: pagination, filters, ranges, and truncation that tells the agent how to narrow its next request. Claude Code caps tool responses at 25,000 tokens by default. ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents))

**Safety and determinism**
10. **Make every command run non-interactively**: `--non-interactive`, `--wait <dur>` instead of polling loops, `--idempotency-key`, and optimistic concurrency (`--after <id>`). ([Board CLI](https://vercel.com/docs/board/cli-reference))
11. **Provide scoped permissions and approval hooks** (Board grants and sandbox policy; ui-sdk's `allow` callback and `source: "agent"`), and mark destructive tools with MCP annotations. ([Board](https://vercel.com/blog/introducing-vercel-board), [ui-sdk Agents](https://ui-sdk.dev/docs/agents), [MCP tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools))
12. **Give the agent a validate-then-execute loop**: a plan file, a validator script, then apply. ([Skill best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))

**Docs and discovery**
13. **Ship a skill** (`SKILL.md` with a precise third-person `description`, body under 500 lines, references loaded only when needed). ([Agent Skills spec](https://agentskills.io/specification), [best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
14. **Publish `llms.txt` plus a `.md` copy of every page.** Split the index by audience (ui-sdk has one `llms.txt` per framework). ([llmstxt.org](https://llmstxt.org/), [ui-sdk llms.txt](https://ui-sdk.dev/llms.txt))
15. **Put version-matched docs and readable source where the agent already looks**: package Markdown, `LLMS.md` and `AGENTS.md` in the repo, or vendored source. ([Effect blog](https://effect.website/blog/the-one-weird-git-trick-that-makes-coding-agents-more-effect-ive/), [ui-sdk Agents](https://ui-sdk.dev/docs/agents))
16. **Measure with evals or benchmarks** (tool calls, tokens, time, cost, success) and publish the harness. ([ui-sdk benchmark](https://ui-sdk.dev/docs/agents#benchmark), [Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents))

---

## (b) The four examples

### UI SDK — https://ui-sdk.dev/
- **What it does:** "A library of behaviors for agents to build and drive" user interfaces. Instead of handing an agent a finished `Select`, it gives it the parts (`createPopup`, `createSelection`, `createTypeahead`) so the agent can also assemble an autocomplete, a combobox, or something new. It ships 50+ behaviors that work in React, Vue, Svelte, Solid, Web Components, and Angular. ([home](https://ui-sdk.dev/))
- **Agent features:**
  - A component skill gives the agent a workflow to follow.
  - Each package includes Markdown docs for the installed version.
  - A testing kit lets the agent check keyboard behavior, focus, and ARIA. ([Agents](https://ui-sdk.dev/docs/agents))
  - `createAgent()` adds an **agent bridge**: `agent.snapshot()` lists components, their state, labels, and available `actions`, and `agent.act({steps:[{ref:"Project name", action:"setValue", args:["Atlas"]}]})` calls the component's own API. Apps can approve or refuse an action with an `allow` callback, and change callbacks receive `source: "agent"`. The same tools can be registered through WebMCP. ([Agents](https://ui-sdk.dev/docs/agents))
  - The benchmark (Sonnet in Claude Code, median of 3 runs, React) needed 17 tool calls, 291k tokens, 56 s, and $0.138 with browser tools, against 2 calls, 21.8k tokens, 13 s, and $0.021 with the bridge. When the same ui-sdk screen was driven with browser tools, costs matched the other libraries: "the difference comes from the tools." The harness is in `benchmarks/agent`. ([Agents § Benchmark](https://ui-sdk.dev/docs/agents#benchmark))
  - `llms.txt` is a router: one sentence says which file to read for which goal, with one `llms.txt` per framework and per area, plus "Open as Markdown" on every page. ([llms.txt](https://ui-sdk.dev/llms.txt))
- **Principles shown:** composable tested primitives (#3), a semantic action API instead of screen scraping (#4), version-matched docs in the package (#15), per-audience llms.txt (#14), approval hooks (#11), and published benchmarks (#16).

### Effect — https://effect.website/
- **What it does:** Its pitch is "Reliable TypeScript for the AI era." The site argues that LLMs write better Effect code because of "predictable structure," a "typed feedback loop: detailed error traces show what failed, enabling precise self-repair," and built-in error handling. ([home](https://effect.website/))
- **Agent features:**
  - The "Quick start LLM guide" says to **vendor the library source with `git subtree`** (`--prefix=repos/effect --squash`), then add an `AGENTS.md` rule saying to treat `repos/` as read-only reference, prefer its patterns over web search, and never edit or import from it. Optionally, ask the agent to write small pattern files such as `agent-patterns/effect-schema.md`. ([blog](https://effect.website/blog/the-one-weird-git-trick-that-makes-coding-agents-more-effect-ive/))
  - The guide's reasons: web fetch returns "isolated code snippets… token inefficient and leads to highly fragmented context"; docs say what an API does but not how it is used; and `node_modules` is often compiled, and agents are "deoptimized from exploring" gitignored directories. ([blog](https://effect.website/blog/the-one-weird-git-trick-that-makes-coding-agents-more-effect-ive/))
  - Both `Effect-TS/effect` and `Effect-TS/effect-smol` ship an `LLMS.md` at the repo root. It tells agents to use only that doc and `./packages` source, "not `node_modules` or any other external documentation." `effect-smol` also has `AGENTS.md`. (checked with `gh api repos/Effect-TS/effect-smol/contents`)
- **Not found:** `effect.website/llms.txt`, `/docs/llms.txt`, and `/llms-full.txt` all returned 404 on 2026-12-04. No Effect MCP server is linked from the homepage. **[unverified: whether an official Effect MCP server exists]**
- **Principles shown:** typed errors as a self-repair signal (#7), source code as documentation and agents reading code over prose (#15), and `AGENTS.md` pointers (#15).

### json-render — https://github.com/vercel-labs/json-render
- **What it does:** "AI generates interfaces from natural language, and json-render renders them from JSON specs **constrained to a catalog of components and actions you define**… predictable and type-safe, with no arbitrary code execution." It does not call a model itself. ([README](https://github.com/vercel-labs/json-render))
- **How it works:**
  - `defineCatalog` declares each component's Zod `props`, `slots`, and a `description`. `defineRegistry` maps catalog types to real components.
  - `catalog.prompt()` **generates the system prompt from the catalog**, so the agent's instructions come from the same source as the runtime schema.
  - The catalog also exposes `validate(spec)` returning a `SpecValidationResult`, and core exports `validateSpec`. ([API core](https://json-render.dev/docs/api/core.md), [Specs](https://json-render.dev/docs/specs.md))
  - The spec is a flat `root` plus an `elements` map keyed by ID, and SpecStream (JSONL) renders while the model is still writing.
  - One catalog targets React, Vue, Svelte, Solid, React Native, PDF, email, Remotion, Ink, Slack cards, and more, and `@json-render/mcp` covers MCP Apps.
- **Repo layout for agents:** a root `AGENTS.md`, `.claude/`, `.cursor/`, and `.agents/` directories, and a `skills/` folder with **one `SKILL.md` per package** (core, react, shadcn, mcp, and others, plus `skill-creator`). The site serves `llms.txt` and `.md` copies of pages. ([repo tree](https://github.com/vercel-labs/json-render), [llms.txt](https://json-render.dev/llms.txt))
- **Principles shown:** constrained output against a schema or catalog (#2), a single source of truth for prompt, types, and validation (#2, #12), a skill per package (#13), and llms.txt (#14).

### Vercel Board — https://vercel.com/blog/introducing-vercel-board
- **What it does:** A "headless communication primitive and message store" for coordinating many agents. It has channels, threads, labels, tasks with leases and dependencies, and two-way sync with Slack and GitHub. It works with any harness (Claude Code, Codex, OpenCode, and others), and you install it with `npx skills add vercel/board`. ([blog](https://vercel.com/blog/introducing-vercel-board))
- **CLI patterns:** ([CLI reference](https://vercel.com/docs/board/cli-reference))
  - Every subcommand has `--json`, which prints "one JSON document."
  - On failure, `--json` prints one JSON document on **stderr** with a `reason` (for example `board_not_found`, `timeout`, `nothing_ready`, `claim_not_held`), and **"`next` lists commands that fix it."**
  - Exit codes are documented: 0 success, 1 failure or timeout, 2 usage error, 130 Ctrl-C, 143 SIGTERM. `tasks run` passes through its child's exit code.
  - `--wait 10m` on claim avoids polling. `--idempotency-key` makes a post happen once. `--after <ID>` fails with `newer_message` if the thread moved on.
  - Global `--non-interactive` and `--no-color` flags.
  - `vercel board schedule <id> "Check CI" --in 5m` lets an agent schedule its own follow-up.
- **Structured data:** versioned JSON Schemas (`security-finding@1`) are registered with `schemas create`. Board validates posted data so agents "read fields directly without extracting them from the raw message text." ([blog](https://vercel.com/blog/introducing-vercel-board))
- **Safety:** grants scoped by path (`--can 'security/=read,post'`), `grants explain`, an audit trail of who did what, and `sandboxPolicy()`, which gives a sandboxed agent board access with no credential inside it and a network allowlist. ([blog](https://vercel.com/blog/introducing-vercel-board))
- **Principles shown:** JSON output and machine-readable errors with next steps (#6, #7), non-interactive and idempotent commands (#10), schema-validated messages (#2), least-privilege grants (#11), and distribution as a skill (#13).

---

## (c) Cross-cutting patterns with evidence

### 1. Constrained, schema-validated output
- json-render: the catalog plus Zod props limits what the model can emit, and `validate()` checks the result. ([README](https://github.com/vercel-labs/json-render), [API](https://json-render.dev/docs/api/core.md))
- Board: registered, versioned schemas are validated at post time. ([blog](https://vercel.com/blog/introducing-vercel-board))
- MCP: tools may declare an `outputSchema` and return `structuredContent`, and should also return the serialized JSON as text for backwards compatibility. ([MCP tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools))
- Anthropic: "clearly describing (and enforcing with strict data models) expected inputs and outputs." ([post](https://www.anthropic.com/engineering/writing-tools-for-agents))

### 2. Catalogs and registries the agent can search
- shadcn's MCP server lets agents "browse, search, and install components from registries" configured in `components.json` (`"@acme": "https://acme.com/r/{name}.json"`). ([shadcn MCP](https://ui.shadcn.com/docs/mcp))
- json-render's catalog doubles as the prompt (`catalog.prompt()`). ([README](https://github.com/vercel-labs/json-render))
- Anthropic: offer a `search_tools` tool, or lay tools out as files (`./servers/<name>/<tool>.ts`) so the agent loads only the definitions it needs. ([Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp))

### 3. Docs written for agents: llms.txt, `.md` pages, AGENTS.md
- llms.txt format: an H1 (the only required part), a blockquote summary, optional prose, then H2 sections of `[name](url): notes` lists. The spec also proposes serving `page.md` beside each HTML page and a `Link: rel="alternate"; type="text/markdown"` header. ([llmstxt.org](https://llmstxt.org/))
- Real examples:
  - ui-sdk and json-render ship llms.txt files that link to `.md` pages. ([ui-sdk](https://ui-sdk.dev/llms.txt), [json-render](https://json-render.dev/llms.txt))
  - Vercel ships [`/docs/llms.txt`](https://vercel.com/docs/llms.txt).
  - Effect does not ship one (404 on 2026-12-04); it uses in-repo `LLMS.md` instead.
- AGENTS.md is "a README for agents." The nearest file in the directory tree takes precedence, and explicit chat prompts override everything. It is used in over 60k repositories. ([agents.md](https://agents.md/))
- Codex concatenates AGENTS.md files from the repo root down to the current directory (later files win), supports `AGENTS.override.md`, and stops at `project_doc_max_bytes`, 32 KiB by default, so **keep it short**. ([Codex docs](https://developers.openai.com/codex/guides/agents-md))
- Effect argues that **source code is better documentation for agents** than prose written for humans. ([blog](https://effect.website/blog/the-one-weird-git-trick-that-makes-coding-agents-more-effect-ive/))

### 4. Non-interactive flags and JSON output
- `gh`: `--json` takes a list of fields, and running `--json` with no fields lists the field names, so the flag documents itself. `--jq` and `--template` filter output inside the CLI. ([gh formatting](https://cli.github.com/manual/gh_help_formatting))
- Board: `--json` on every subcommand, `--non-interactive`, `--no-color`, and blocking `--wait` instead of polling. ([CLI ref](https://vercel.com/docs/board/cli-reference))

### 5. Errors that are actionable and machine-readable
- MCP separates **protocol errors** (JSON-RPC) from **tool execution errors** (`isError: true`), which "contain actionable feedback that language models can use to self-correct and retry." Example: "Invalid departure date: must be in the future. Current date is 08/08/2025." ([MCP tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools))
- Anthropic: write error responses that "clearly communicate specific and actionable improvements, rather than opaque error codes or tracebacks." ([post](https://www.anthropic.com/engineering/writing-tools-for-agents))
- Board: the error has a `reason` to branch on plus `next` commands that fix it, and exit codes are documented. ([CLI ref](https://vercel.com/docs/board/cli-reference#exit-codes))
- Effect: typed errors and detailed traces as "a typed feedback loop" for self-repair. ([home](https://effect.website/))
- Skill scripts should "solve, don't defer": handle error conditions in the script instead of leaving them to Claude. ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))

### 6. Progressive disclosure and a small context footprint
- Skills load in three levels: metadata (`name` up to 64 characters, `description` up to 1024) at about 100 tokens is loaded for every skill at startup; the `SKILL.md` body (under 5,000 tokens recommended, under 500 lines) loads when the skill is activated; `scripts/`, `references/`, and `assets/` load only when needed. ([Agent Skills spec](https://agentskills.io/specification), [Anthropic skills post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills))
- "The context window is a public good." Keep references one level deep, add a table of contents to long reference files, and don't offer too many alternatives. ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Loading every MCP tool definition up front can mean "hundreds of thousands of tokens before reading a request," and intermediate results pass through the model twice (for example, an extra 50,000 tokens for a 2-hour meeting transcript). ([Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp))
- Playwright MCP enables extra capability groups only on request (`--caps vision,pdf,devtools`). ([README](https://github.com/microsoft/playwright-mcp))
- Claude Code skills can set `disable-model-invocation: true` so a task skill runs only when the user types `/name`. ([Claude Code skills](https://code.claude.com/docs/en/skills))

### 7. CLI plus skill vs. MCP vs. code
- Playwright's own README: coding agents "increasingly favor CLI–based workflows exposed as SKILLs over MCP because CLI invocations are more token-efficient: they avoid loading large tool schemas and verbose accessibility trees." MCP remains better for "persistent state, rich introspection," and long-running loops. ([Playwright MCP](https://github.com/microsoft/playwright-mcp))
- Cloudflare: "LLMs are better at writing code to call MCP, than at calling MCP directly," because models have seen far more TypeScript than synthetic tool-call tokens. Code Mode turns MCP schemas into a typed API with doc comments and runs the code in an isolated sandbox. ([Code Mode](https://blog.cloudflare.com/code-mode/))
- Anthropic: code execution lets the agent filter data before it reaches the model, run loops and conditionals in one step, keep sensitive data out of context, and save reusable functions as skills. ([Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp))
- Skills can bundle deterministic scripts that "Claude can run… without loading either the script or the PDF into context." ([skills post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills))

### 8. Semantic state and actions instead of pixels
- The ui-sdk bridge's `snapshot()` returns refs, labels, values, and actions, and `act()` calls them, cutting tokens by about 91–92% compared with accessibility-tree browsing. ([ui-sdk Agents](https://ui-sdk.dev/docs/agents))
- Playwright MCP uses "structured accessibility snapshots" with no vision model, for "deterministic tool application." ([README](https://github.com/microsoft/playwright-mcp))
- The ranking: an app-level action API beats accessibility snapshots, which beat screenshots.

### 9. Typed validation, plan-validate-execute, dry runs
- Skill best practices describe the "plan-validate-execute" workflow: analyze, write a plan file (`changes.json`), validate it with a script, execute, verify. The loop is "run validator → fix errors → repeat." ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- The ui-sdk testing kit checks keyboard behavior, focus, and ARIA after the agent builds a component. ([Agents](https://ui-sdk.dev/docs/agents))
- **[unverified]** No source here documents a general `--dry-run` convention for agent CLIs. The closest primary-source patterns are plan-file validation, idempotency keys, and `--after` concurrency guards (Board).

### 10. Safety and permissions
- MCP: servers MUST validate all tool inputs, and clients MUST treat tool annotations as untrusted unless the server is trusted. ([MCP tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools))
- Anthropic: annotations disclose open-world or destructive tools. ([post](https://www.anthropic.com/engineering/writing-tools-for-agents))
- Board: grants, `grants explain`, an audit trail, and a credential-free sandbox policy. ui-sdk: an `allow` callback. Skills: install only from trusted sources and audit bundled code first. ([Board](https://vercel.com/blog/introducing-vercel-board), [ui-sdk](https://ui-sdk.dev/docs/agents), [skills post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills))

### 11. Naming and descriptions
- Namespace tools by service and resource (`asana_projects_search`). Use unambiguous parameter names (`user_id`, not `user`). Write descriptions as you would brief a new hire. Small description edits produced large gains (SWE-bench). ([post](https://www.anthropic.com/engineering/writing-tools-for-agents))
- Write skill descriptions in the third person, saying both what the skill does and when to use it. ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))

### 12. Evaluate
- Anthropic's whole method is evaluation-driven: build a prototype, run evals, then let agents improve the tools. ([post](https://www.anthropic.com/engineering/writing-tools-for-agents))
- Build evaluations before writing extensive skill documentation. ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- ui-sdk publishes a reproducible benchmark measuring tool calls, tokens, time, cost, and correctness. ([Agents](https://ui-sdk.dev/docs/agents#benchmark))

---

## (d) Anti-patterns

- **Wrapping every API endpoint 1:1 as a tool**, or returning everything (`list_all`, `read_logs`). ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents))
- **Too many or overlapping tools** with vague purposes, which distract the agent. ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents))
- **Loading every tool schema up front**, or piping large intermediate results through the model. ([Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp), [Playwright](https://github.com/microsoft/playwright-mcp))
- **Opaque error codes or tracebacks** with no fix suggested. ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents), [MCP](https://modelcontextprotocol.io/specification/2025-11-25/server/tools))
- **Cryptic IDs and low-level fields** (`uuid`, `mime_type`, `256px_image_url`) in responses. ([Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents))
- **Making the agent drive the UI by screenshots or DOM clicks** when an action API could exist. ([ui-sdk benchmark](https://ui-sdk.dev/docs/agents#benchmark))
- **Docs written only for humans, or only compiled code in `node_modules`**; relying on web-fetched snippets. ([Effect](https://effect.website/blog/the-one-weird-git-trick-that-makes-coding-agents-more-effect-ive/))
- **Skill problems**: offering too many options ("pypdf, or pdfplumber, or…"), deeply nested references, time-sensitive text, Windows-style paths, assuming packages are installed, and first- or second-person descriptions. ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- **Interactive prompts or polling loops** in commands agents call. Prefer `--non-interactive` and `--wait`. ([Board CLI](https://vercel.com/docs/board/cli-reference))
- **Unbounded AGENTS.md files.** Codex silently stops reading at 32 KiB. ([Codex](https://developers.openai.com/codex/guides/agents-md))
- **Trusting third-party skills or tool annotations blindly.** ([MCP](https://modelcontextprotocol.io/specification/2025-11-25/server/tools), [skills post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills))

---

## (e) Sources (all fetched 2026-12-04)

User examples
- UI SDK home — https://ui-sdk.dev/
- UI SDK "Built for Agents" — https://ui-sdk.dev/docs/agents
- UI SDK llms.txt — https://ui-sdk.dev/llms.txt
- Effect home — https://effect.website/
- Effect LLM guide (git subtree) — https://effect.website/blog/the-one-weird-git-trick-that-makes-coding-agents-more-effect-ive/
- Effect `LLMS.md` / `AGENTS.md` — https://github.com/Effect-TS/effect-smol (and https://github.com/Effect-TS/effect)
- json-render README and repo tree — https://github.com/vercel-labs/json-render
- json-render llms.txt, Specs, API core — https://json-render.dev/llms.txt, https://json-render.dev/docs/specs.md, https://json-render.dev/docs/api/core.md
- Introducing Vercel Board — https://vercel.com/blog/introducing-vercel-board
- Board CLI reference — https://vercel.com/docs/board/cli-reference

Anthropic / MCP
- Writing effective tools for agents — https://www.anthropic.com/engineering/writing-tools-for-agents
- Code execution with MCP — https://www.anthropic.com/engineering/code-execution-with-mcp
- Equipping agents with Agent Skills — https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- Agent Skills specification — https://agentskills.io/specification
- Skill authoring best practices — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- Claude Code skills — https://code.claude.com/docs/en/skills
- MCP spec, Tools (2025-11-25) — https://modelcontextprotocol.io/specification/2025-11-25/server/tools

Conventions and other tools
- llms.txt proposal — https://llmstxt.org/
- Vercel docs llms.txt — https://vercel.com/docs/llms.txt
- AGENTS.md — https://agents.md/
- Codex AGENTS.md guide — https://developers.openai.com/codex/guides/agents-md
- GitHub CLI formatting — https://cli.github.com/manual/gh_help_formatting
- shadcn MCP server — https://ui.shadcn.com/docs/mcp
- Playwright MCP (CLI+skills vs MCP) — https://github.com/microsoft/playwright-mcp
- Cloudflare Code Mode — https://blog.cloudflare.com/code-mode/

Not checked or not found: Stripe CLI, wrangler/`cf` agent docs, Cursor rules docs, and the Claude Code hooks/plugins pages were not fetched (time budget). No official Effect MCP server was found. `effect.website/llms.txt` returns 404.
