---
name: pr-watch
description: >
  Watch a GitHub pull request's comment threads for responses and new
  comments, classify each one, and act — answering questions in-thread and
  dispatching subagents to implement concrete requested changes. Works on any
  open PR: threads left by a prior /pr-review-loop run, by human reviewers, or
  by other tools. Use when the user wants to watch a PR, respond to review
  comments, handle review feedback, "babysit the PR comments", or resume
  following up on an already-reviewed PR without re-reviewing it.
metadata:
  author: Subvisual
  version: 0.2.0
---

<what-to-do>

Watch a pull request's comment threads and act on what arrives: poll for
replies, new comments, and new commits; classify each response; answer,
concede, dispatch a fix, or escalate. You are the coordinator. Replying in a
thread you do yourself; any change to the PR's code happens in a subagent you
dispatch. You do not edit code yourself.

This skill posts no review of its own — it picks up threads that already
exist (or arrive while watching), whoever created them. To review a PR first
and then watch it, use `/pr-review-loop` instead; this skill is its watch
half, standalone.

Run these phases in order:

1. **Preflight** — resolve the PR, auth, identity, and a local worktree.
2. **Baseline** — record every thread (agent-marked and external) in a state table.
3. **Watch** — poll for replies, new comments, and new commits.
4. **Classify & act** — per response: answer, concede, dispatch an action, or escalate.
5. **Dispatch subagents** — one per action; bundle only near-identical
   actions; collision-prone actions run in sequence, disjoint ones in parallel.
6. **Exit & report** — when all threads are terminal or the watch window ends.

</what-to-do>

<supporting-info>

## Parameters

Defaults if the user did not specify:

- `pr` — inferred from the current branch via `gh pr view`. If that fails, ask.
- `poll_interval` — 120 seconds
- `watch_window` — 30 minutes per invocation
- `max_reply_rounds` per thread — 1 reasoned pushback reply, then `needs-human`
- `marker` — `<!-- pr-review-loop -->`, appended to every comment the skill
  posts (invisible in rendered markdown). Shared with `/pr-review-loop` so
  either skill recognises the other's threads as agent-owned.

## Phase 1 — Preflight

1. `gh auth status` — abort with a clear message if not authenticated.
2. Resolve the PR: `gh pr view <pr> --json number,url,state,headRefName,baseRefName,headRepositoryOwner,isCrossRepository`. If `state` is not `OPEN`, stop and report.
3. Resolve identity: `self=$(gh api user --jq .login)`. Everything authored by `$self` with the marker is "ours"; everything else is "external".
4. Resolve repo: `gh repo view --json nameWithOwner`.
5. Create a worktree on the PR head branch — all code reading and all action
   subagents happen here, never in the main checkout:

   ```bash
   git fetch origin "pull/<n>/head:pr-review/<n>"
   git worktree add .worktrees/pr-review-<n> "pr-review/<n>"
   ```

6. If `isCrossRepository` is true, note it: pushing fixes requires
   "maintainer can modify" on the fork. If a later push is rejected, mark the
   affected threads `needs-human` instead of retrying.

## Phase 2 — Baseline

Build the state table that drives the rest of the run. One row per thread:

```
{ thread_id, root_comment_id, origin: "agent"|"external", path, line,
  status, reply_rounds: 0, action_commit: null }
```

Statuses: `awaiting-response`, `action-queued`, `action-dispatched`,
`replied`, `resolved`, `needs-human`.

1. Fetch all review threads via GraphQL (this is also where thread IDs for
   resolution come from):

   ```bash
   gh api graphql -f query='query($o:String!,$r:String!,$p:Int!){
     repository(owner:$o,name:$r){pullRequest(number:$p){
       reviewThreads(first:100){nodes{id isResolved
         comments(first:50){nodes{databaseId author{login} body path line}}}}}}}' \
     -f o=<owner> -f r=<repo> -F p=<n>
   ```

2. Rows whose root comment is by `$self` and carries the marker → `origin: agent`.
   If the last comment in such a thread is by someone else, that comment is an
   unprocessed response — route it through Phase 4 now. Otherwise
   `status: awaiting-response`.
3. Every other unresolved thread → `origin: external`, and it goes straight
   into Phase 4 classification — human review comments are handled exactly
   like responses, whether they predate this run or arrive during it.
4. Also fetch PR-level conversation comments
   (`gh api "repos/{owner}/{repo}/issues/<n>/comments" --paginate`): external
   ones become rows with `path: null`.
5. Record the head SHA and the newest comment timestamp as the poll cursor.
   Print the table. An empty table is fine — keep watching; new comments may
   arrive.

## Phase 3 — Watch

Loop until every row is `resolved` or `needs-human`, or `watch_window`
expires:

1. Poll:
   - Review-comment replies: `gh api "repos/{owner}/{repo}/pulls/<n>/comments" --paginate`,
     keep items newer than the cursor authored by someone other than `$self`.
     Items with `in_reply_to_id` matching a tracked root are responses; items
     without are **new external threads** — add rows for them.
   - PR-level comments: same endpoint pattern under `issues/<n>/comments`.
   - Head SHA: if it changed, the author pushed. Diff the new commits in the
     worktree (`git fetch` + `git log old..new -p`) and check each open
     `agent` thread — if the pushed code addresses the finding, reply
     confirming and resolve the thread (see Phase 4, "author fixed it").
   - PR state: if closed or merged, stop and report.
2. Route every new response/thread through Phase 4, dispatch any queued
   actions through Phase 5, then advance the cursor.
3. If nothing new: wait `poll_interval` before the next poll — use the
   harness's scheduler/wake-up mechanism if it has one, otherwise `sleep` in
   Bash. Back off to 2× the interval after three consecutive empty polls.

## Phase 4 — Classify & act

For each new response (or external thread), decide exactly one of:

- **Concrete action requested.** The commenter asks for a specific change, or
  agrees with an open finding in a way that delegates the fix ("good catch,
  fix it", "please update the others too"). → `status: action-queued`, with
  the requested change written down in one sentence. Goes to Phase 5.
- **Question.** Answer it in-thread yourself from the diff/worktree — cite
  `file:line`. No subagent, no code change. `status: replied`.
- **Pushback** (against a finding in an agent-owned thread). Evaluate it
  honestly against the code. If they are right, concede in one short reply
  and resolve the thread (agent-owned only). If you still believe the
  finding, reply **once** with the strongest concrete evidence
  (`reply_rounds: 1`) — any further disagreement → `needs-human`.
  Never ping-pong.
- **Author fixed it themselves** (says "done"/"fixed", or Phase 3 detected a
  covering commit). Verify against the current head in the worktree — do not
  take their word for it. Fixed → reply confirming, resolve the thread.
  Not actually fixed → reply pointing at exactly what remains, one round.
- **Ambiguous.** Ask one clarifying question in-thread. Still ambiguous after
  their reply → `needs-human`.

External threads classify the same way — the only differences: a concrete
external request still becomes an action, and you never resolve a thread you
did not open unless the requester delegated the fix and the fix is pushed.

Replying to a review thread:

```bash
gh api "repos/{owner}/{repo}/pulls/<n>/comments/<root_comment_id>/replies" -f body='... <marker>'
```

Resolving (GraphQL, thread id from Phase 2):

```bash
gh api graphql -f query='mutation($t:ID!){resolveReviewThread(input:{threadId:$t}){thread{isResolved}}}' -f t=<thread_id>
```

## Phase 5 — Dispatch subagents

**Bundling rule.** Default is one subagent per queued action. Bundle several
actions into a single subagent **only when the actions are near-identical**:
the same mechanical change repeated — a pattern occurring across multiple
files, or multiple comments pointing at the same recurring pattern in one
file (e.g. three comments all flagging the same misused helper). "Same file"
or "same area" is not enough; the test is *same change, different location*.
Never bundle two unrelated fixes just because they are both small.

**Collision groups.** After bundling, partition the queued actions into
collision groups: two actions share a group when their changes are likely to
collide — they touch any of the same files, or the same feature (a function
and its call sites, code and its tests, two changes in the same module).
When unsure whether two actions collide, put them in the same group — a
needless serialisation is cheaper than a conflicted merge.

**Scheduling.** Groups run in parallel: dispatch the first agent of every
group in one batch. Within a group, strictly in sequence — each agent starts
from the previous one's commits. Never two agents of the same group at once.

**Workspaces.**

- One group → it works directly in the PR worktree on the head branch.
- Multiple groups → each group gets its own branch and worktree off the
  current head SHA, and its agents stack commits there:

  ```bash
  git worktree add -b pr-review/<n>-g<k> .worktrees/pr-review-<n>-g<k> <head_sha>
  ```

Each action subagent receives a self-contained prompt — no session history:

- The absolute worktree path and branch name.
- The full text of every comment thread it is acting on, with `path:line`.
- The requested change, in your one-sentence form, per thread.
- The repo's test command (read from `package.json`, `mix.exs`, etc.).
- Instructions: touch only what the thread(s) ask for; no drive-by refactors;
  run the tests; commit once with a present-tense subject and a body listing
  which comment(s) it addresses; return JSON
  `{"status":"done","commit":"<sha>","summary":"..."}` or
  `{"status":"blocked","reason":"..."}`.

After each subagent returns `done`:

1. Verify the commit exists and tests passed (re-run them in that group's
   worktree if the subagent's output does not show real test output). Only
   then dispatch the next agent of the same group.
2. Single-group run: push the head branch and reply as below.

**Integration (multi-group runs).** When a group's last agent finishes, the
coordinator folds it into the PR head branch — serially, never two
integrations at once:

1. Fetch the latest head, rebase the group branch onto it, fast-forward the
   head branch. Groups are file-disjoint, so this should be clean — on any
   conflict, mark the group's threads `needs-human`, leave its branch and
   worktree for a human, and skip its push.
2. Run the test suite on the integrated result.
3. Push the head branch. Rebasing the unpushed group branch is fine; the PR
   branch itself only ever moves by fast-forward — never force-push it.
4. Remove the group's worktree and branch.

Once a fix is pushed (either path), reply in each covered thread: what
changed, the pushed short SHA (rebase rewrites SHAs — cite the pushed one,
not the subagent's). Resolve the thread only if the requester unambiguously
delegated the fix; otherwise leave it open for them and set
`status: replied`.

On `blocked`, failing tests, a conflicted integration, or a rejected push:
do **not** push, do not post a failure comment on the PR — mark the
thread(s) `needs-human` and put the reason in the final report instead.

## Phase 6 — Exit & report

Exit when every row is `resolved` or `needs-human`, or when `watch_window`
expires with rows still open.

Print the state table:

| Thread | Origin | Path:line | Status | Action taken | Commit |

Then one line: `Resolved X / Replied Y / Needs-human Z out of N threads`, and
— if any rows are still open — how to resume: re-invoke this skill on the
same PR.

Leave the worktree in place while threads are open; remove it
(`git worktree remove`) only when every thread is terminal.

## Constraints

- You are the coordinator: replies and thread bookkeeping are yours, code
  changes are subagents'. You never run `Edit`/`Write` on repo code.
- Every posted comment ends with the marker. No exceptions — resumability
  depends on it.
- Never post a review. This skill replies in threads only; a fresh review is
  `/pr-review-loop`'s job.
- At most one pushback reply per thread, then `needs-human`.
- Never force-push, rebase, or amend on the PR branch.
- Never resolve someone else's thread unless they delegated the fix and it is
  pushed.
- Permission mode is not your concern; do not gate behaviour on it.

## Failure modes to watch

- No PR for the current branch → ask the user for a number/URL.
- Author force-pushed the branch → re-fetch, re-anchor open threads by
  `path` + quoted code rather than stored line numbers.
- API rate-limited → back off to 4× `poll_interval`.
- Push rejected (fork without maintainer-edit) → threads `needs-human`,
  explain in the report.

</supporting-info>
