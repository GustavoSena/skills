---
name: pr-description
description: >
  Write or rewrite a pull request title and description. Use when opening a PR,
  when asked to write, improve, or review a PR description, or when a PR body
  needs to be drafted from a branch diff. Produces a concise, human-sounding
  description with Summary, Issue, and Test plan sections.
---

# PR descriptions

Write a PR title and body a reviewer can trust and skim: what changed, why, and how it was verified. Nothing else.

## Gather context first

Read before writing. The description must come from the actual change, not from guesses:

1. The diff: `git diff <base>...HEAD`, or `gh pr diff <N>` for an existing PR.
2. The commit messages on the branch.
3. The tracking issue, if one exists (Linear ID, `#<N>`, or a linked issue).

If you can't tell *why* a change was made from the diff and commits, ask instead of inventing a rationale.

## Format

**Title:** under 70 characters, imperative mood ("Add retry to webhook delivery", not "Added retries" or "This PR adds..."). Follow the repo's existing convention if it has one (e.g. conventional commits).

**Body:**

```
## Summary
<bullets>

## Issue
Closes <REF>

## Test plan
<what was tested and how>
```

- **Summary**: 2–6 bullets covering what changed and why. Lead with the user- or reviewer-visible effect, then implementation notes worth knowing. Skip bullets that just restate a filename from the diff.
- **Issue**: `Closes <REF>` where `<REF>` is the Linear issue ID (`ERN-347`) or the issue number (`#23`), so the issue auto-closes on merge. Omit the whole section only if there is genuinely no tracking issue.
- **Test plan**: what was actually run (commands, suites, manual steps) and what it covered. If something is unverified, say so plainly. Never write a test plan for tests that weren't run.

Anything a reviewer must know that doesn't fit these sections (breaking change, migration, follow-up work, known limitation) gets its own short paragraph or section. Don't add empty ceremony sections.

## Style

The description should read like an engineer wrote it in two minutes, not like a press release.

Hard rules:

- No em dashes (—) or en dashes (–). Use a comma, colon, period, or parentheses instead.
- No emojis.
- No bold inline-header bullets ("**Performance:** improved performance..."). Just say the thing.
- No filler: "In order to" → "To", "Due to the fact that" → "Because", "It is important to note that" → cut, "has the ability to" → "can".
- No chat artifacts: "Let me know if...", "I hope this helps", "Here is a summary of...".
- No generic conclusions ("This sets the stage for future improvements"). End on the last concrete fact.

Watch for these AI tells and rewrite them:

- **Puffery**: "crucial", "pivotal", "robust", "seamless", "comprehensive", "enhances", "leverages", "streamlines". Say what the change does concretely: "cuts p95 latency from 800ms to 200ms", not "significantly enhances performance".
- **Fake-depth -ing tails**: "...ensuring reliability", "...improving maintainability" tacked onto a bullet. Either state the real mechanism or cut the tail.
- **Rule of three**: don't force bullets or clauses into groups of three for rhythm.
- **Passive/subjectless fragments**: "Validation was added" → "Add validation to the signup form"; "No config needed" → "This works without configuration".
- **Vague attributions**: "this follows best practices" → name the practice or cut it.
- **Copula avoidance**: "This PR serves as a refactor of..." → "This refactors...".

One exception to generic writing advice: a PR description is inherently version-scoped, so describing the change as a change ("was", "now", before/after) is correct here. Do not convert it to timeless present-tense documentation.

## Output

- **Drafting for a new PR**: output the title on one line, then the body in a fenced block, ready to paste or pass to `gh pr create`.
- **Rewriting an existing PR**: show the proposed title and body, and update the PR (`gh pr edit <N> --title ... --body ...` or the forge's API) only after the user confirms.
