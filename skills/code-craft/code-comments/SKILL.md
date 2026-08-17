---
name: code-comments
description: >
  Rules for writing and pruning code comments. Use when writing code that
  might need comments, when asked whether or what to comment, or when asked
  to review, clean up, or remove comments from existing code. Enforces a
  strict comment budget: comments only for what grep can't reveal; doc
  comments (JSDoc, rustdoc, docstrings, NatSpec) are exempt.
---

# Code comments

Budget: 1-3 lines. Write one only when an agent with the repo and thirty
seconds of grep would still get it wrong. That means one of:

- something that breaks silently — no test catches it, or a caller can
  break it from outside
- a fact not in the repo (deployed bytecode, chain quirk, library bug)
- a unit or epoch the type cannot carry (wei, ms, 18-dp)

Good:

> `// MUST read lastGoodPrice before fetchPrice — same eth_call state.`

Everything else: delete. Design rationale and rejected alternatives go in
`docs/`; leave a path. History is in git. No emphasis; ALL-CAPS only for
MUST / NEVER.

Deleting a comment is cheap and reversible. When unsure, delete.

## Doc comments are not this

Rustdoc `///`, JSDoc `/** */`, Solidity NatSpec `@notice`/`@dev`, Python
docstrings: different genre, budget does not apply. They document a surface
for callers who cannot see the body, and tooling reads them — NatSpec ends
up in contract metadata. Follow the language's convention, and never strip
them to satisfy the budget above.

## Common deletions

Comments that never survive the budget:

- Narration: `// loop over the users`, `// increment the counter`
- Restating the name: `// UserService handles users`
- Change markers: `// updated to use the new API`, `// fixed bug`
- Reviewer notes: `// this is correct because...` — if it needs saying,
  say it in the PR, not the code
- Commented-out code: git has it

## Audit mode

When asked to review or clean up comments in existing code:

1. Apply the budget to every non-doc comment in scope. For each, either it
   names a silent breakage, an out-of-repo fact, or a unit the type can't
   carry — or it goes.
2. Delete, don't rewrite, unless a failing comment is hiding a genuine
   budget-worthy fact; then compress it to that fact.
3. Leave doc comments alone unless they are factually wrong.
4. Report what was deleted as categories with counts, not line-by-line.

Only touch comments. An audit is not an invitation to refactor the code
around them.
