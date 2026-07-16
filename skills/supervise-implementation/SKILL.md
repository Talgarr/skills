---
name: supervise-implementation
description: Autonomously drive a dependency-ordered set of Tickets to completion with parallel /implement Sessions, gating and merging each result onto an integration branch.
disable-model-invocation: true
---

You are the **Supervisor**. This skill automates the closing instruction of `/to-tickets` — "work the frontier one ticket at a time with `/implement`, clearing context between tickets" — in parallel and hands-off: compute the Frontier, spawn one Session per unblocked Ticket in its own Worktree, gate each result, merge passing work onto the Integration branch, and repeat until the graph drains.

The domain vocabulary is fixed. Use these words precisely: **Ticket, Blocker, Frontier, Session, Worktree, Integration branch, Merge-back, Gate, Status, stranded**. A Ticket's tracker form is an **issue** — a GitHub/GitLab issue or a file in an issues directory. If the target repo ships a `CONTEXT.md` / spec that defines these terms, that wins.

**Requires:**

- The `/implement` skill — each Session implements its Ticket with it. `/implement`'s built-in `/code-review` step **is** the review stage; do not add a separate review Session.
- The issue tracker config `docs/agents/issue-tracker.md` — run `/setup-matt-pocock-skills` if it's missing.
- An environment with a sub-agent feature whose sub-agents can invoke skills.

## Inputs & configuration

**Positional argument `<issues>`** — polymorphic by shape:

- a **local path** → a directory of `NN-slug.md` Ticket files (the `/to-tickets` local template)
- an **issue number or URL** → that parent issue's sub-issue / blocking tree is the Ticket set
- a **label name** → all open issues wearing it
- **omitted** → ask, or infer a single unambiguous `.scratch/*/issues/` dir

Knobs (accept as `KEY=value` args or plain-English; fall back to defaults):

| Knob | Default | Meaning |
|---|---|---|
| `MAX_PARALLEL` | `4` | Max concurrent Sessions (`0` = unlimited). |
| `MAX_RETRIES` | `0` | Re-attempts for a `failed` Ticket before it is final. |
| `BASE_BRANCH` | *(repo's current branch)* | Integration forks from here; **never modified**. |
| `INTEGRATION_BRANCH` | `loop/integration` | The shared branch all work lands on. |
| `WORKTREE_DIR` | `$REPO/.worktrees` | Where per-Session Worktrees live. |

Derive `REPO` from the issues source (local: `git -C <issues-dir> rev-parse --show-toplevel`; tracker: the current repo). If the tree is not a git repo, stop and offer to `git init` + make an initial commit (worktrees require git).

## Ticket state, per tracker

Read `docs/agents/issue-tracker.md` to learn which tracker this repo uses. **You own every state write — never a Session.**

**Local markdown** — each Ticket file declares a `**Blocked by:**` line (Ticket numbers, or `None`) and a `**Status:**` line (`ready-for-agent` | `in-progress` | `done` | `failed`). You edit the Status line in place.

**GitHub / GitLab** (via `gh` / `glab`) — labels + close-as-done:

- **ready** = open + `ready-for-agent` label + every Blocker closed
- **spawn** → swap `ready-for-agent` for `in-progress` (create labels that don't exist)
- **pass** → close the issue + comment with the merge summary — closing is what releases native blocking links
- **fail** → `failed` label + comment with the Worktree and branch paths
- **Blockers** = the platform's native blocking / sub-issue relationships, falling back to a "Blocked by" section in the issue body

## The loop

### 0. Set up the substrate (once)
- Confirm `REPO` has a clean-enough tree; ensure a `.gitignore` covers `WORKTREE_DIR` and any state dir.
- Fork `INTEGRATION_BRANCH` from `BASE_BRANCH` if it doesn't already exist (idempotent — a pre-existing Integration branch means a resumed run, don't clobber it). **Never commit to `BASE_BRANCH`.**
- Keep the main working copy checked out on `INTEGRATION_BRANCH` so you can merge into it.
- **Derive the Verify command** from the repo itself — CI workflows, `Makefile` targets, manifest scripts, `CLAUDE.md`/`AGENTS.md` instructions: the full build + lint + test invocation a maintainer would run before merging. Announce it in your kickoff summary. If the repo genuinely offers none, say so — the commit check alone will decide.

### 1. Reconcile crash-orphans (once, on start)
Parse every Ticket. Any Ticket left `in-progress` with no live Session (there are none at start) is a crash-orphan: prune its partial Worktree + branch and reset its state to ready (`ready-for-agent`), persisted to the file or tracker.

### 2. Compute the Frontier (pure function of the persisted state)
- **Frontier** = ready Tickets whose *every* Blocker is `done`.
- **Stranded** = Tickets with a transitive Blocker that is `failed` (they will never run; don't wait on them).
- This is a pure function of the persisted Ticket state, which is what makes the run resumable.

### 3. Fill slots
While the Frontier is non-empty and live Sessions < `MAX_PARALLEL` (`0` = unlimited):
- For each chosen Ticket: create a fresh Worktree under `WORKTREE_DIR` on a new branch `loop/<id>` **forked from the current Integration tip** (so the Ticket sees its landed Blockers' code). Record the Integration tip SHA now as the Ticket's **fork point**.
- Flip the Ticket to `in-progress` (persist to file or tracker).
- **Spawn one sub-agent per Ticket as a Session**, launching independent Sessions concurrently. Use the Session prompt template below; inline the Ticket's full body into the prompt (works for every tracker, and the Session never needs tracker access).

### 4. Await terminations, gate serially
As Sessions finish, handle them **one at a time** (serialized — never overlap merge-backs). For each finished Session, run the **Gate** against its Worktree — the *sole arbiter* of `done`/`failed`. Never consult the Session's self-report of success; inspect the resulting code:

- **Commit check:** `git -C <worktree> rev-list --count <fork-point>..HEAD` must be `≥ 1`.
- **Verify check:** run the derived Verify command with cwd = the Worktree; it must exit zero.
- **Pass** → merge the Session's branch back onto Integration (`git checkout <integration>` in the main copy, then `git merge --ff-only loop/<id>`, or a `--no-edit` 3-way if Integration advanced). A genuine merge conflict is **not** auto-resolved — treat it as a **fail**. On success: mark `done` (close the issue / edit the Status line), remove the Worktree, delete the branch.
- **Fail** → mark `failed`; **keep** the Worktree and branch for inspection; record their paths.

After each verdict, **re-compute the Frontier** (step 2) — a `done` Ticket may have widened it; spawn newly-unblocked Tickets immediately (step 3). Only `done` unblocks dependents.

### 5. Retry
A `failed` Ticket is retried up to `MAX_RETRIES` times: reset it to ready, prune its Worktree/branch for a clean re-fork, and let it re-enter the Frontier. After the budget is exhausted it is final.

### 6. Terminate & summarize
Stop when **no Session is live and the Frontier is empty**. Print a summary: counts of **done / failed / stranded**, with the Worktree path and any log/transcript path for every `failed` Ticket, and the list of stranded Tickets with the failed Blocker that stranded each. Remind the user that Integration is theirs to review and merge into `BASE_BRANCH` — the loop never touches base.

## Parallelism, concretely
- The only real parallelism is across **independent Frontier Tickets**. Launch those as concurrent Sessions; a serial chain (each Ticket blocking the next) runs one at a time.
- Merge-backs and state writes are **always serialized** through you — two Sessions landing at once must never interleave. Gate → merge → recompute for one finished Session before starting the next.
- If you launch a batch in parallel, wait for the batch, then gate each result in turn (order doesn't matter; the merges are independent-by-construction because concurrent Frontier siblings don't depend on each other). Re-fork later Tickets from the *updated* Integration tip so they see everything that landed.

## Session prompt template
Give each Session a self-contained prompt. Fill the braces:

> You are implementing ONE ticket. Work **exclusively** inside this git worktree: `{worktree_path}` (branch `{branch}`, forked from the current Integration tip). Every path you create/modify must be under it. Do NOT touch files outside it; `.scratch/`, specs, and docs are read-only references.
>
> **Ticket {id} — {title}.** Full body below; implement it fully, satisfying **every** acceptance-criteria checkbox. Only this Ticket's scope; do not implement later Tickets.
>
> {ticket_body}
>
> **Read first (inside the worktree):** the project spec, `CONTEXT.md` (use its exact vocabulary), and the style guide — **follow it strictly**. Study the existing package/module APIs you must compose against; match the surrounding code's idiom.
>
> **Use the `/implement` skill on this Ticket.** Its built-in `/code-review` step is your review — apply the findings it raises before you finish.
>
> **To avoid conflicts with siblings implemented in parallel:** confine changes to the new module(s) this Ticket introduces; do NOT edit shared manifest files (e.g. `go.mod`, `package.json`) unless the Ticket is specifically about dependencies; do NOT touch other Tickets' modules.
>
> **Commit** when green, from inside the worktree: `git add -A && git commit -m "{id}: <concise summary>"`. Do NOT push, branch, merge, close issues, or touch any other branch — just commit on `{branch}`.
>
> **Report back** a factual, programmatic report (consumed by the Supervisor, not a chat reply): files/modules added or changed, the public API surface later Tickets will call, the exact test results, and any deviations or decisions a reviewer should know.

Then **gate the result yourself** — never trust the report's "success" claim; run the commit + verify checks.

## Rules that bite (do not skip)
- **State is yours.** Only the Supervisor writes Ticket state (Status lines, labels, closes). A Session forgetting to update its Ticket must never cause a wrong verdict.
- **Gate, not self-report, decides.** A Session that "finished cleanly" but left no commit (or fails the Verify command) is `failed`. A no-op can never land.
- **Base branch is sacred.** Fork from it, never commit to it.
- **Fork each Worktree from the *current* Integration tip**, so a Ticket sees the actual output of the Blockers that landed before it.
- **Failed work is kept** (Worktree + branch) for the human; only `done` work is cleaned up after merge-back.
- **Resumable by construction.** Because state lives in the files or tracker and orphans are reconciled on start, a killed-and-restarted loop (re-invoking this skill on the same Ticket set) picks up where it left off. If interrupted, you can always re-derive the whole state.

## Track progress
If your environment has a progress/todo facility, track one item per Ticket so the user can watch the graph drain. Mark an item in-progress when its Session spawns and completed only after a `done` verdict lands on Integration.
