# ticket-loop skill

An [agent skill](https://skills.sh) that turns a coding agent into a **Supervisor**: it drives a dependency-ordered set of ticket files to completion by spawning one isolated worker **Session** per unblocked ticket in its own git worktree, gating each result, and merging passing work onto a shared integration branch until the whole graph is done.

The skill is written agent-neutral — it names no specific agent or tool. Any agent with a mechanism for delegating a task to a parallel worker can run it.

## Install

```bash
# From a local checkout
npx skills add /path/to/this/repo

# Once published to GitHub
npx skills add <owner>/<repo>
```

Then point your agent at an issues directory (e.g. `.scratch/<feature>/issues/`) and say "run the loop".

## Ticket format

Tickets are `NN-slug.md` files, each declaring:

```markdown
**Blocked by:** 01, 02   (or None)
**Status:** ready-for-agent
```

See [skills/ticket-loop/SKILL.md](skills/ticket-loop/SKILL.md) for the full loop: Frontier computation, the Gate, merge-back, retries, stranding, and resume.

## License

[MIT](LICENSE)
