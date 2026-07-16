# Talgarr's agent skills

My personal collection of [agent skills](https://skills.sh) — reusable instruction sets for coding agents. Each skill lives under `skills/<name>/` and is written agent-neutral: no specific agent or tool is named, so any agent with the required capabilities can run it.

## Install

```bash
# From a local checkout
npx skills add /path/to/this/repo

# Once published to GitHub
npx skills add Talgarr/skills

# A single skill only
npx skills add Talgarr/skills --skill ticket-loop
```

## Skills

| Skill | What it does |
|---|---|
| [ticket-loop](skills/ticket-loop/SKILL.md) | Turns the agent into a **Supervisor** that drives a dependency-ordered set of ticket files to completion: one isolated worker **Session** per unblocked ticket in its own git worktree, a Gate on every result, passing work merged onto a shared integration branch until the graph is done. |

## License

[MIT](LICENSE)
