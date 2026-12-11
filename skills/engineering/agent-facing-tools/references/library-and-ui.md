# Library, SDK and app UI checklist

Applies the core rules to code an agent writes against, and to applications an agent operates. Reference designs: UI SDK, json-render, Effect.

## Library and SDK

- **Composable primitives with tests.** Ship the parts (UI SDK's `createPopup`, `createSelection`) as well as finished pieces, each with tests, so the agent assembles new things from verified parts.
- **Typed errors.** Errors as typed values with detailed traces give the agent a feedback loop: the compiler or the trace says what failed and where (Effect's pitch).
- **Catalog as single source.** When the agent generates structured output, define the allowed parts once (json-render's `defineCatalog` with Zod props), derive the prompt from it (`catalog.prompt()`), and validate output against it (`catalog.validate(spec)`). Prompt, types and validation cannot drift apart.
- **Streamable, flat formats.** A flat map keyed by ID (json-render's `root` plus `elements`) streams as JSONL and patches cleanly; deep nesting does not.
- **A verification kit.** Give the agent a way to check its work (UI SDK's kit checks keyboard behaviour, focus and ARIA) so "done" is observable.
- **Readable, version-matched source.** Ship Markdown docs inside the package for the installed version, and make source easy to read: agents skip gitignored `node_modules` and compiled output. Effect's approach: vendor the library source into `repos/` with `git subtree` and point `AGENTS.md` at it as read-only reference.

## App UI an agent drives

Rank of interfaces, best first: an app-level action API, then structured accessibility snapshots, then screenshots.

- Expose an **agent bridge**: `snapshot()` returns each component's ref, label, state and available actions; `act({steps: [...]})` calls the component's own API. UI SDK measured 2 tool calls and 21.8k tokens against 17 calls and 291k tokens for browser tools on the same task.
- Let the app approve or refuse each action (an `allow` callback) and tag agent-originated changes (`source: "agent"`) for audit and undo.
- Register the same actions through WebMCP or MCP so any agent host can reach them.
- When only browser automation is possible, prefer accessibility snapshots (Playwright MCP) over vision.
