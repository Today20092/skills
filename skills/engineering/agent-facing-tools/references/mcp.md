# MCP server and tool API checklist

Applies the core rules to tools an agent calls through MCP or a function-calling API. Sources: the MCP tools spec and Anthropic's "Writing effective tools for agents".

## Tool set

- Fewer tools, each covering a job (`search_contacts`, `schedule_event`), rather than one tool per endpoint (`list_contacts`, `list_users`, `create_event`).
- Namespace by service and resource (`asana_projects_search`) so names stay distinct when many servers load together.
- Optional capability groups behind a flag (Playwright MCP's `--caps vision,pdf`) so the default footprint stays small.
- For large tool sets, a search tool or a file-per-tool layout the agent browses, so only the definitions it needs enter context.

## Descriptions and inputs

- Describe each tool as you would brief a new colleague: what it does, when to use it over its neighbours, what each parameter means. Small description edits move success rates measurably.
- Unambiguous parameter names (`user_id`, not `user`), strict schemas, enums for closed sets.
- Validate every input on the server; treat it as untrusted.

## Results

- Declare an `outputSchema` and return `structuredContent`, plus the same JSON as text for older clients.
- High-signal fields with readable names; resolve IDs to names; offer a `response_format` of `concise` or `detailed`.
- Paginate and truncate with a message that says how to narrow the request. Claude Code caps a tool result at 25,000 tokens by default.

## Errors

- Protocol errors (unknown tool, malformed request) use JSON-RPC errors.
- Execution failures return a normal result with `isError: true` and a message the model can act on: "Invalid departure date: must be in the future. Current date is 08/08/2025."

## Safety

- Annotate tools (`readOnlyHint`, `destructiveHint`, `openWorldHint`) so clients can gate them; clients treat annotations from untrusted servers as hints only.
- Scope credentials to the job; keep secrets out of tool results.
