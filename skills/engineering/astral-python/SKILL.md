---
name: astral-python
description: Build and maintain Python projects with Astral's uv, Ruff, and ty toolchain. Use when creating, changing, testing, linting, formatting, type-checking, packaging, or running Python projects and scripts.
---

# Astral Python projects

Use the complete Astral toolchain for Python: uv for environments, dependencies, packaging, and execution; Ruff for formatting and linting; and ty for type checking. New projects use all three.

## Read the project

Inspect `pyproject.toml`, `uv.lock`, the README, task scripts, and CI configuration relevant to the request. Preserve the project's Python versions, dependency groups, and commands. Classify the work as creating a new project, maintaining an Astral project, or migrating an existing project before changing its toolchain.

Preserve the configured formatter, linter, and type checker unless the task includes migrating them. Before replacing Black, Flake8, isort, mypy, Pyright, or another gate, account for its rules, suppressions, plugins, CI integration, and supported Python version; migrate configuration and verify equivalent coverage before removing it.

## Run with uv

Run every Python command through `uv run`; add packages with `uv add`.

Use `uvx` for an ad hoc tool evaluation; add a development dependency when the project or CI needs a reproducible version.

## Check with Ruff and ty

Run the narrowest relevant tests, then Ruff formatting and linting and ty type checking. Use the project's pinned commands when configured.

For a new project, add Ruff and ty as development dependencies and configure both in `pyproject.toml`:

```text
uv add --dev ruff ty
uv run ruff format --check .
uv run ruff check .
uv run ty check
```

Expose one check command that runs the format check, lint, ty and tests, for example a `scripts/check.py` run with `uv run`. CI and agents run that command.

For an existing project missing one or more quality tools, evaluate the missing Astral tool with `uvx`. Pin a missing tool only when the task is setup or migration; otherwise report the uvx result:

```text
uvx ruff format --check .
uvx ruff check .
uvx ty check
```

Done when the check command passes and, for a new project or a migration, ruff and ty are in the dev dependency group and `uv.lock`.
