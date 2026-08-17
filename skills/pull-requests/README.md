# Pull Requests

Skills for the life of a pull request: describing it, reviewing it, and seeing the review through.

## Skills

- **[pr-description](./pr-description/SKILL.md)** — Write or rewrite a PR title and body from the branch diff. Concise, human-sounding, with Summary, Issue, and Test plan sections.
- **[pr-review-loop](./pr-review-loop/SKILL.md)** — Review a PR, leave inline comments, then watch it for responses and act on them — answering questions in-thread and dispatching subagents for concrete requested changes.
- **[pr-watch](./pr-watch/SKILL.md)** — Watch an already-reviewed PR's threads, classify each comment, and act. Picks up threads left by humans, other reviewers, or a prior `/pr-review-loop` run.

## Workflow

```
 1. PR Description   Draft the title and body
       |
 2. PR Review Loop   Review, comment, and follow through
       |
 3. PR Watch         Resume watching without re-reviewing
```

Already have a description? Start at step 2. Someone else reviewed it? Jump straight to step 3.
