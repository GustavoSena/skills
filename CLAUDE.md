# Repo Conventions

This file tells Claude Code how this repo is organized.

## Skill organization

Skills are organized into bucket folders under `skills/`:

- `pull-requests/` — PR description, review, and follow-through
- `code-craft/` — how code itself should read

Every skill must have:

- A one-line reference in the top-level `README.md`
- An entry in the relevant plugin's `skills` array in `.claude-plugin/marketplace.json`
- A one-line entry in its bucket's `README.md` (e.g. `skills/pull-requests/README.md`), with the skill name linked to its `SKILL.md`

## Adding a new skill

1. Copy `template/SKILL.md` into a new folder under `skills/<bucket>/`.
2. The folder name must match the `name` field in the frontmatter.
3. Add the skill path to the relevant plugin in `.claude-plugin/marketplace.json`.
4. Add a one-line entry in the bucket's `README.md`.
5. Add a one-line reference in the top-level `README.md` reference table.

## Secrets

This repo is public. No credentials, tokens, API keys, or account passwords in any
`SKILL.md`. A skill that needs an authenticated call documents the shape of the
call and reads the secret from an environment variable — it never inlines the value.
Skills tied to a single client's codebase belong in that repo's own skills folder,
not here.
