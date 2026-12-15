# Coldtea AGENTS.md field study: working notes

Source: [What the 100 biggest GitHub repos put in their AGENTS.md files](https://www.coldtea.ai/blog/agents-md-field-study), Ohans Emmanuel, published August 21, 2026. Consult the source for the full study and copyable baseline.

## What the study covers

The root `AGENTS.md` files of the 100 most-starred GitHub repositories that had one, read on August 21, 2026. It describes what large projects write; it does not show that any rule improves outcomes. These files work as operating manuals: orientation and verification make up about half their content.

Topics the files most often cover, most common first: explicit don't-rules, commit and PR guidelines, testing instructions, code style and linting, links to other docs, CI and pre-commit checks, build and setup commands, project structure, security and secrets. Less common: error-handling rules, naming conventions, and a single-test command. Use the list to spot a missing topic, not as a score.

The article's eight-item self-check is: at least one explicit don't; commit/PR conventions; how to run tests; style/lint commands; required pre-PR checks; build/setup commands; project map; and a single-test command. These are prompts for a tailored review, not pass/fail requirements.

## Shape of the article's starter

The suggested template orders concise sections for project overview, structure, setup/build, testing, style, Git workflow, and boundaries. It uses concrete commands and paths; recommends both full-suite and focused test commands; links deeper documentation rather than duplicating it; and includes project-specific prohibitions around tests, unrelated changes, dependencies, secrets, and reporting failures. The article advises replacing placeholders, deleting inapplicable material, and tailoring the result.

Keep root guidance useful across the project; place genuinely local guidance in nested files when the repo already uses that pattern.
