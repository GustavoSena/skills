# Skills

A Claude Code plugin marketplace exposing Gustavo Sena's personal workflow skills.

## Language

**Skill**:
A single `SKILL.md` directory loadable by Claude Code. Has frontmatter (`name`, `description`) and prose instructions.
_Avoid_: command, slash command (those are how it's invoked, not what it is)

**Plugin**:
A collection of skills installable via the marketplace as a single unit.
_Avoid_: package, bundle

**Bucket**:
A top-level folder under `skills/` that groups skills by workflow domain. Currently `pull-requests/` and `code-craft/`.
_Avoid_: category, group

**Marketplace**:
The registry (`.claude-plugin/marketplace.json`) exposing multiple plugins from this one repo. Registered as `gustavo`.
_Avoid_: registry, store

**Thread**:
One review conversation on a PR — the inline comment plus its replies. `/pr-watch` classifies threads, not individual comments.
_Avoid_: comment chain, discussion

## Relationships

- The **Marketplace** exposes many **Plugins**
- A **Plugin** contains many **Skills**, all in the same **Bucket**
- `/pr-description` writes the PR body; `/pr-review-loop` reviews it and then hands off to the same watch logic as `/pr-watch`
- `/pr-watch` resumes on any open PR without re-reviewing it
