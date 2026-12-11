# CLI checklist

Applies the core rules to a command-line tool. Vercel Board's CLI and GitHub's `gh` are the reference designs.

## Output

- `--json` on every command, printing exactly one JSON document to stdout. Human formatting stays the default for terminals.
- Selectable fields: `--json name,state,url`. Running `--json` with no fields lists the available fields (as `gh` does), so the flag documents itself.
- An in-tool filter (`--jq`, `--template`) so the agent trims output before it reaches context.
- Defaults that keep output short: a sensible `--limit`, and a trailing hint such as `"truncated": true, "next": "--page 2"` when results were cut.
- `--no-color` and plain output when stdout is not a terminal.

## Errors and exit codes

- With `--json`, failures print one JSON document to **stderr**: `{"reason": "board_not_found", "message": "...", "next": ["vercel board create ..."]}`. `reason` is a stable code; `next` lists commands that fix it.
- Documented exit codes: 0 success, 1 failure, 2 usage error, and the signal codes (130, 143). A wrapper command passes through its child's code.
- Usage errors name the bad flag and show the valid values.

## Running unattended

- `--non-interactive` (or detect no TTY): never prompt; fail with a reason that names the flag to pass instead.
- `--yes` or explicit flags for every confirmation.
- `--wait <duration>` that blocks until the condition or timeout, replacing polling loops.
- `--idempotency-key` on writes so a retried call happens once.
- Concurrency guards such as `--after <id>`, failing with a reason when state moved on.
- A preview of destructive changes (plan output, `--check`) before applying them.

## Discovery

- `--help` on every command with one runnable example. Keep it accurate; it is the agent's first lookup.
- Ship a skill that teaches the jobs, not the flags: which command answers which task, and the order to run them. Install it with the tool (`npx skills add <owner>/<repo>` is one distribution path).
