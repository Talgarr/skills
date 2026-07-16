# ticket-loop

Packaging and distribution of the ticket-loop skill. The loop's own domain language (Ticket, Blocker, Frontier, Gate, …) is defined in [skills/ticket-loop/SKILL.md](skills/ticket-loop/SKILL.md); this glossary covers the terms around it.

## Language

**Skill**:
A reusable instruction set for a coding agent, defined by a `SKILL.md` file with `name` and `description` frontmatter.
_Avoid_: prompt, command, plugin

**Skill Repo**:
A git repository laid out so the `skills` CLI can discover and install its Skills (`skills/<name>/SKILL.md`).
_Avoid_: package, library

**Install name**:
The name a Skill is installed and addressed under; fixed by the Skill's directory name inside the Skill Repo.

**Session**:
The role of an isolated worker executing one Ticket. A role, not a technology — any parallel-worker mechanism an agent offers can play it.
_Avoid_: sub-agent, subprocess (implementation choices, not the concept)

**Supervisor**:
The agent running the loop: schedules Sessions, owns every Status write, gates and merges their output.
_Avoid_: orchestrator, main agent
