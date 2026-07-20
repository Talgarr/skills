---
name: supervise-implementation
description: Spawn parallel /implement sub-agents to drive a dependency-ordered set of tickets to completion, merging passing work onto an integration branch.
disable-model-invocation: true
---

You are the Supervisor. Spawn sub-agents to implement tickets in dependency order, each in its own git worktree, and merge passing work onto an integration branch until every ticket is done, failed, or stranded behind a failure.

Requires the `/implement` skill (its built-in `/code-review` is the review stage) and an environment whose sub-agents can invoke skills.

## Arguments

- **tickets** (positional; the only required input) - a local issues directory of `NN-slug.md` files, or a parent issue number/URL whose sub-issue tree is the set. Omitted: infer a single unambiguous candidate, else ask.
- **max parallel** - how many Sessions run at once. Default `4`.
- **base branch** - what the integration branch forks from, never modified. Default: the repo's default branch.

Everything else is yours to decide, not configuration.

## Tracking

Tickets live in the repo's issue tracker - read `docs/agents/issue-tracker.md` and read/write ticket state (blocking edges, status) the way it describes. If the file is missing, ask to run `/setup-matt-pocock-skills`. Only you write ticket state - never a sub-agent.

## Setup (once)

- Create an integration branch forked from the base branch, named by you to reflect the task. If a previous run left one, reuse it - that's a resume. Keep the main working copy on it.
- Derive the verify command from the repo (CI workflows, Makefile, manifest scripts, `CLAUDE.md`/`AGENTS.md`): the build + lint + test invocation a maintainer would run before merging. Announce it. Validate it currently passes.
- Worktrees always live in `.worktrees/` at the repo root; make sure it's gitignored.

## The loop

1. **Frontier**: tickets ready to start whose every blocker is done. Tickets blocked (transitively) by a failed ticket are **stranded** - report them, don't wait on them.
2. **Spawn**: for each frontier ticket, up to max parallel - create a fresh worktree in `.worktrees/` on a new branch forked from the current integration tip, record that fork point, mark the ticket in-progress, and launch a sub-agent Session (independent Sessions concurrently):
   > Work only inside the git worktree `{path}` on branch `{branch}` - touch nothing outside it. Use `/implement` on this ticket:
   >
   > {ticket}
   >
   > Validate `{verify_command}` passes before committing. Commit your work on `{branch}` when done.

3. **Gate, then merge - one finished Session at a time.** Never trust the Session's own report; check the worktree: at least one commit past the fork point, and the verify command exits zero in it. Pass: merge the branch into integration, mark the ticket done, delete the worktree and branch. If a merge conflict happens, launch a sub-agent Session into it's own worktree with the merge conflict and the two ticket to resolve the conflict. Fail: mark it failed and **keep** the worktree and branch for inspection. Failed is final - re-running the skill is the retry.
4. After each merge, recompute the frontier and spawn the newly unblocked immediately.
5. Stop when nothing is running and the frontier is empty. Report done / failed / stranded, with worktree and branch paths for every failure. The integration branch is the user's to review and merge - never commit to the base branch.
