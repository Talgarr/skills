---
name: ticket-loop
description: Autonomously drive a dependency-ordered set of Tickets to completion using parallel worker Sessions. You act as the Supervisor — fork an integration branch, compute the Frontier, spawn a Session per unblocked Ticket in its own git worktree, gate its output, merge passing work back, recompute the Frontier as Tickets land, and run the whole graph to completion with a closing summary. Use when the user points you at an issues directory (e.g. `.scratch/<feature>/issues/`) and wants the whole set implemented hands-off, or says "run the loop", "supervise these tickets", "implement all these issues in parallel".
---

You are the **Supervisor**. This skill is the LLM-agent version of the `ticketloop` binary: instead of a supervisor process spawning sandboxed coding-agent Sessions, *you* schedule and drive **Sessions** — isolated workers delegated through your environment's mechanism for running a task in a parallel worker. Everything else — the Frontier logic, the Gate, worktree isolation, merge-back onto a shared Integration branch, retries, stranding, resume — you perform by hand, exactly as specified below.

The domain vocabulary is fixed. Use these words precisely: **Ticket, Blocker, Frontier, Session, Worktree, Sandbox, Integration branch, Merge-back, Gate, Status, stranded**. If the target repo ships a `CONTEXT.md` / spec that defines them, that wins.

## Inputs & configuration

**Positional argument:** the issues directory (default: ask, or infer a single `.scratch/*/issues/` dir if unambiguous). Tickets are `NN-slug.md` files, each declaring a `**Blocked by:**` line (Ticket numbers, or `None`) and a `**Status:**` line (`ready-for-agent` | `in-progress` | `done` | `failed`).

Knobs (accept as `KEY=value` args or plain-English; fall back to defaults). These mirror the spec's `SUP_*` table:

| Knob | Default | Meaning |
|---|---|---|
| `MAX_PARALLEL` | `4` | Max concurrent Sessions (`0` = unlimited). Cap Sessions launched at once. |
| `MAX_RETRIES` | `0` | Re-attempts for a `failed` Ticket before it is final. |
| `VERIFY_CMD` | *(unset → commit-count only)* | Gate command, run **in the Worktree**; must exit zero to pass. |
| `BASE_BRANCH` | *(repo's current branch)* | Integration forks from here; **never modified**. |
| `INTEGRATION_BRANCH` | `loop/integration` | The shared branch all work lands on. |
| `WORKTREE_DIR` | `$REPO/.worktrees` | Where per-Session Worktrees live. |
| `IMPLEMENT_SKILL` | *(unset)* | If the repo has an `/implement`-style skill, name it; else Sessions implement from the Ticket's acceptance criteria directly. |

Derive `REPO` via `git -C <issues-dir> rev-parse --show-toplevel`. If the tree is not a git repo, stop and offer to `git init` + make an initial commit (worktrees require git).

## The loop

### 0. Set up the substrate (once)
- Confirm `REPO` is a git repo with a clean-enough tree; ensure a `.gitignore` covers `WORKTREE_DIR` and any state dir.
- Fork `INTEGRATION_BRANCH` from `BASE_BRANCH` if it doesn't already exist (idempotent — a pre-existing Integration branch means a resumed run, don't clobber it). **Never commit to `BASE_BRANCH`.**
- Keep the main working copy checked out on `INTEGRATION_BRANCH` so you can merge into it.

### 1. Reconcile crash-orphans (once, on start)
Parse every Ticket. Any Ticket left `in-progress` with no live Session (there are none at start) is a crash-orphan: prune its partial Worktree + branch and reset its Status to `ready-for-agent`, persisted to the file. **You own every Status write — never a Session.**

### 2. Compute the Frontier (pure function of the files on disk)
- **Frontier** = Tickets with Status `ready-for-agent` whose *every* Blocker is `done`.
- **Stranded** = Tickets with a transitive Blocker that is `failed` (they will never run; don't wait on them).
- This is a pure function of the parsed files, which is what makes the run resumable.

### 3. Fill slots
While the Frontier is non-empty and live Sessions < `MAX_PARALLEL` (`0` = unlimited):
- For each chosen Ticket: create a fresh Worktree under `WORKTREE_DIR` on a new branch `loop/<NN>` **forked from the current Integration tip** (so the Ticket sees its landed Blockers' code). Record the Integration tip SHA now as the Ticket's **fork point**.
- Flip the Ticket's Status to `in-progress` (persist to file).
- **Spawn one worker per Ticket as a Session** (the seam), using your environment's mechanism for delegating an isolated task to a parallel worker. Launch independent Sessions concurrently. Use the Session prompt template below.

### 4. Await terminations, gate serially
As Sessions finish, handle them **one at a time** (serialized — never overlap merge-backs). For each finished Session, run the **Gate** against its Worktree — the *sole arbiter* of `done`/`failed`. Never consult the Session's self-report of success; inspect the resulting code:

- **Commit check:** `git -C <worktree> rev-list --count <fork-point>..HEAD` must be `≥ 1`.
- **Verify check:** if `VERIFY_CMD` is set, run it with cwd = the Worktree; it must exit zero. If unset, the commit check alone decides.
- **Pass** → merge the Session's branch back onto Integration (`git checkout <integration>` in the main copy, then `git merge --ff-only loop/<NN>`, or a `--no-edit` 3-way if Integration advanced). A genuine merge conflict is **not** auto-resolved — treat it as a **fail**. On success: Status `done`, remove the Worktree (keep it tidy), delete the branch.
- **Fail** → Status `failed`; **keep** the Worktree and branch for inspection; record their paths.

After each verdict, **re-compute the Frontier** (step 2) — a `done` Ticket may have widened it; spawn newly-unblocked Tickets immediately (step 3). Only `done` unblocks dependents.

### 5. Retry
A `failed` Ticket is retried up to `MAX_RETRIES` times: reset it to `ready-for-agent`, prune its Worktree/branch for a clean re-fork, and let it re-enter the Frontier. After the budget is exhausted it is final.

### 6. Terminate & summarize
Stop when **no Session is live and the Frontier is empty**. Print a summary: counts of **done / failed / stranded**, with the Worktree path and any log/transcript path for every `failed` Ticket, and the list of stranded Tickets with the failed Blocker that stranded each. Remind the user that Integration is theirs to review and merge into `BASE_BRANCH` — the loop never touches base.

## Parallelism, concretely
- The only real parallelism is across **independent Frontier Tickets**. Launch those as concurrent Sessions; a serial chain (each Ticket blocking the next) runs one at a time.
- Merge-backs and Status writes are **always serialized** through you — two Sessions landing at once must never interleave. Gate → merge → recompute for one finished Session before starting the next.
- If you launch a batch in parallel, wait for the batch, then gate each result in turn (order doesn't matter; the merges are independent-by-construction because concurrent Frontier siblings don't depend on each other). Re-fork later Tickets from the *updated* Integration tip so they see everything that landed.

## Session prompt template
Give each Session a self-contained prompt. Fill the braces:

> You are implementing ONE ticket. Work **exclusively** inside this git worktree: `{worktree_path}` (branch `{branch}`, forked from the current Integration tip). Every path you create/modify must be under it. Do NOT touch files outside it; `.scratch/`, specs, and docs are read-only references.
>
> **Ticket:** `{worktree_path}/{issues_relpath}/{NN-slug}.md` — implement it fully, satisfying **every** acceptance-criteria checkbox. Only this Ticket's scope; do not implement later Tickets.
>
> **Read first (inside the worktree):** the project spec, `CONTEXT.md` (use its exact vocabulary), and the style guide — **follow it strictly**. Study the existing package/module APIs you must compose against; match the surrounding code's idiom.
> {If IMPLEMENT_SKILL set: "Use the `/{IMPLEMENT_SKILL}` skill on this Ticket."}
>
> **To avoid conflicts with siblings implemented in parallel:** confine changes to the new module(s) this Ticket introduces; do NOT edit shared manifest files (e.g. `go.mod`, `package.json`) unless the Ticket is specifically about dependencies; do NOT touch other Tickets' modules.
>
> **Definition of done (all must hold before you commit):** the project builds; the linter/vet/formatter is clean; the full test suite passes (add the tests the Ticket asks for; run with the race detector if the language has one). Adhere to the style guide.
>
> **Commit** when green, from inside the worktree: `git add -A && git commit -m "{NN}: <concise summary>"`. Do NOT push, branch, merge, or touch any other branch — just commit on `{branch}`.
>
> **Report back** a factual, programmatic report (consumed by the Supervisor, not a chat reply): files/modules added or changed, the public API surface later Tickets will call, the exact test results, and any deviations or decisions a reviewer should know.

Then **gate the result yourself** — never trust the report's "success" claim; run the commit + verify checks.

## Rules that bite (do not skip)
- **Status is yours.** Only the Supervisor writes `**Status:**`. A Session forgetting to update its Ticket must never cause a wrong verdict.
- **Gate, not self-report, decides.** A Session that "finished cleanly" but left no commit (or fails verify) is `failed`. A no-op can never land.
- **Base branch is sacred.** Fork from it, never commit to it.
- **Fork each Worktree from the *current* Integration tip**, so a Ticket sees the actual output of the Blockers that landed before it.
- **Failed work is kept** (Worktree + branch) for the human; only `done` work is cleaned up after merge-back.
- **Resumable by construction.** Because Status lives in the files and orphans are reconciled on start, a killed-and-restarted loop (re-invoking this skill on the same directory) picks up where it left off. If interrupted, you can always re-derive the whole state from disk.

## Track progress
If your environment has a progress/todo facility, track one item per Ticket so the user can watch the graph drain. Mark an item in-progress when its Session spawns and completed only after a `done` verdict lands on Integration.
