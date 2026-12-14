# Prompt audit: what applies to AGENTS.md

Source: [prompt-audit.md](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) in `anthropics/skills`, read 2026-12-13. The source also covers API request code, tool definitions and per-model behavior. In Claude Code, `/claude-api prompt-audit` runs all of it.

The audit finds instructions that no longer **fit** the model, the project, or each other. Fit can mean adding text. Length alone is never a finding, and a clean file gets no edits.

## Target model

A workaround that one model needs is dead weight on the next. Judge against the models that read the file: the one the user names, else the one running this review. The model claims below are about current Claude models, so when another vendor's agent also reads the file, mark a model-based finding low confidence. Stale facts and conflicts hold for every model.

## The question for each line

Could the agent already know this, from training or by looking at the repository?

- **Keep** what only the author knows: product and audience, unwritten conventions, environment facts, hard judgment calls, and the reasons behind constraints.
- **Candidate** for removal: trained defaults ("write clean code"), behavior the model shows unprompted, and fixes for a model no longer in use.

`git blame` and the commit message show why a line was added and how old it is.

## Findings

| Pattern | Fix |
| --- | --- |
| **Stale fact**: a path, command, flag or version the repository contradicts | Correct or remove it. Generated or gitignored paths and installed tools' own flags are not contradicted by being absent |
| **Conflict**: two instructions that load together and disagree | Quote both. Match the older to the newer by `git blame`, or to what the code shows. A nested file whose own directory explains its different rule is an override, not a conflict |
| **Pressure**: stacked `CRITICAL`, `MUST`, `NEVER` with no reason | State the rule once at normal volume, with its reason. Current models over-apply shouted rules |
| **Hedge**: "try to", "if possible" on a real requirement | State it as a requirement |
| **Booster**: "be thorough", "think step by step", "double-check your work" | Remove, or name the specific check and the failure it catches |
| **Choreography**: numbered steps for work that needs judgment | State the outcome, the constraints and how to verify. Keep steps where order matters |
| **Prohibition run**: several "don't" lines with no reason | Keep those with a reason or a real constraint; restate the rest as the wanted behavior |
| **Blanket approval**: "ask before any change that affects others" | Name the destructive, irreversible, outward-facing or shared-resource actions that need approval, and let routine work proceed |
| **Delegation mandate**: "always use subagents" | Say when delegation pays: separable pieces large enough to repay the start-up reading |
| **Sediment**: one incident's rule, PR numbers, "no longer", "now works differently" | State the current rule alone, or remove it if it would not help most sessions |
| **Unenforced rule**: a mechanical rule that a linter, hook or CI could check | Recommend the check; keep the line until the check exists |

## Keep, even when a pattern matches

- Exact commands for fragile operations: migrations, releases, auth, anything destructive.
- Prohibitions against a failure that still happens here.
- Security rules and safety checks.
- Copies that agree and cause no errors.
- A line naming what to try before reporting a blocker.

## Confidence

- **High**: the repository contradicts the line, or current vendor documentation does.
- **Medium**: it matches a row above, with a reason tied to the target model.
- **Low**: it only looks dated. Report it as a flag, with no proposed edit.

Also use a flag when the fix would loosen a prohibition, limit, approval gate or safety rule that has a known owner or reason, and when neither history nor code settles a conflict. Say what the user has to decide.
