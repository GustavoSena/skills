# Skills

Gustavo Sena's personal collection of Claude Code skills, packaged as a plugin marketplace.

## Usage

Register the marketplace in Claude Code:

```
/plugin marketplace add GustavoSena/skills
```

Install a plugin:

```
/plugin install pull-requests@gustavo
/plugin install code-craft@gustavo
```

## Structure

```
skills/
  pull-requests/     # PR description, review, and follow-through
  code-craft/        # how code itself should read
template/            # scaffold for creating new skills
.claude-plugin/      # marketplace registry
```

See `CLAUDE.md` for repo conventions and `CONTEXT.md` for the language used in this repo.

## Plugins

| Plugin          | Description                                                                                          |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| `pull-requests` | Pull request workflow: write the description, review the PR, and follow the review through to resolution. |
| `code-craft`    | Opinionated rules for how code itself should read.                                                   |

## Skills

### Pull Requests

- **[pr-description](./skills/pull-requests/pr-description/SKILL.md)** — Write or rewrite a PR title and body from the branch diff, with Summary, Issue, and Test plan sections.
- **[pr-review-loop](./skills/pull-requests/pr-review-loop/SKILL.md)** — Review a PR, leave inline comments, then watch for responses and act on them.
- **[pr-watch](./skills/pull-requests/pr-watch/SKILL.md)** — Watch an already-reviewed PR's threads, classify each comment, and act — answer in-thread or dispatch a subagent to implement the change.

### Code Craft

- **[code-comments](./skills/code-craft/code-comments/SKILL.md)** — Enforce a strict comment budget: comment only what grep can't reveal. Doc comments are exempt.

## Creating a new skill

See `CLAUDE.md` for the full convention. Short version:

1. Copy `template/SKILL.md` into `skills/<bucket>/<skill-name>/SKILL.md`.
2. Folder name must match the `name` field in the frontmatter.
3. Add the skill path to the relevant plugin in `.claude-plugin/marketplace.json`.
4. Add a one-line entry in the bucket's `README.md` and in the table above.
