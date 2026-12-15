# Adding or updating a skill

## Name and frontmatter

Use a lowercase, hyphenated skill name. The `SKILL.md` frontmatter describes what the skill does and when an agent should load it. Keep the skill's invocation policy when you move it. A skill with `disable-model-invocation: true` loads only when someone names it.

Keep supporting files beside the skill, and update the catalog in the [README](../README.md) when you add, remove or move a skill.

## Categories

Skills live at `skills/<category>/<skill-name>/SKILL.md`. Categories organize the repository and the catalog. Installation still selects a skill by its unique name, and the Skills CLI finds skills in this nested layout. A category folder holds skill folders and has no `SKILL.md` of its own.

The repository starts with Engineering and Productivity. Add a narrower category, such as Architecture or Rust, when enough skills need it. A skill has one folder, even when several topics apply. Category folders do not create category filters in agents' interfaces.

## History

This repository combines the skills that were kept in `skills-making`, `everything-search-skill` and `obsidian-cli`. The Matt Pocock catalog and the ticket-workflow changes it once held have been removed. This repository keeps its existing Git history.
