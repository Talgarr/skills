# Talgarr's agent skills

My personal collection of [agent skills](https://skills.sh) — reusable instruction sets for coding agents. They extend the [mattpocock/skills](https://github.com/mattpocock/skills) ecosystem and compose with its skills (`/to-tickets`, `/implement`, `/code-review`, …). Each skill lives under `skills/<name>/` and is written agent-neutral: no specific agent or tool is named, so any agent with the required capabilities (and the named companion skills) can run it.

## Install

```bash
bunx skills add mattpocock/skills   # companion skills these extend
bunx skills add Talgarr/skills
```

## Skills

| Skill | What it does |
|---|---|
| [gitea-contributor-workflow](skills/gitea-contributor-workflow/SKILL.md) | Holds the contributor boundary for Gitea bot accounts: verifies project-scoped access, publishes changes through task branches and pull requests, and leaves administration, approval, and merge authority to humans. |
| [supervise-implementation](skills/supervise-implementation/SKILL.md) | Turns the agent into a **Supervisor** that drives a dependency-ordered set of Tickets (from `/to-tickets` — local files or GitHub/GitLab issues) to completion: one `/implement` **Session** per unblocked Ticket in its own git worktree, a Gate on every result, passing work merged onto a shared integration branch until the graph is done. |

## Agents global

`~/.agents/AGENTS.md`

```
- When reporting information to me, be extremely concise and sacrifice grammar for the sake of concision.
```

```bash
ln -s ~/.agents/AGENTS.md ~/.claude/CLAUDE.md
```
