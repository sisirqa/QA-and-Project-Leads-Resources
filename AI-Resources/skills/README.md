# AI Skills for This Repo

> **When to use:** when your team uses an AI coding assistant that loads skills (Claude Code and similar tools) and you want the prompt library available without opening this repo.

## What a skill is

A `SKILL.md` file with a short frontmatter (name, description) and a body of instructions. AI assistants read the name and description to decide when to activate the skill, then follow the body. It is plain text with Markdown formatting - no code, matching the rest of this repo.

## What is here

| Skill | Source of truth in the prompt library | Covers |
|-------|----------------------------------------|--------|
| [qa-testing](qa-testing/SKILL.md) | [qa-prompts.md](../prompts/qa-prompts.md) | test ideas, regression scoping, duplicate screening, bug report wording |
| [project-lead-ops](project-lead-ops/SKILL.md) | [project-lead-prompts.md](../prompts/project-lead-prompts.md) | risk seeding, status reports, retro prep, sprint planning drafts |
| [release-requirements](release-requirements/SKILL.md) | [release-and-requirements-prompts.md](../prompts/release-and-requirements-prompts.md) | release notes, story and criteria drafting, UAT plans |
| [prd-work](prd-work/SKILL.md) | [prd-prompts.md](../prompts/prd-prompts.md) | PRD drafting, critical review, story breakdown |

## Installing

- **Claude Code, for yourself:** copy the skill's folder (or just its `SKILL.md`) under your personal skills directory, e.g. `~/.claude/skills/<skill-name>/SKILL.md`.
- **For a project:** place it under the project's `.claude/skills/<skill-name>/SKILL.md` so it loads for everyone working in that repo.
- **Other tools:** most skill-aware assistants follow the same shape - a directory whose name matches the skill's `name:` field, containing that one file. Check your tool's documentation.

The `description:` field is what triggers the skill; keep it specific when adapting it, or the skill either never fires or fires on everything.

## Maintenance and the duplication trade-off

Each skill is a **maintained copy** of its prompt-library file: identical prompts, a matching version line, and this rule - **update both together in the same change**. The duplication is deliberate: a skill must be self-contained to work in a session without this repo open, while the prompt library remains the browsable source of truth linked from the README. If the two drift apart, the library file wins and the skill is out of date - fix or delete the skill.
