# Skills collection

Packaging and distribution of Talgarr's personal agent skills. Each skill defines its own domain language in its `SKILL.md`; this glossary covers the shared packaging terms, plus per-skill terms that needed sharpening.

## Language

### Packaging

**Skill**:
A reusable instruction set for a coding agent, defined by a `SKILL.md` file with `name` and `description` frontmatter.
_Avoid_: prompt, command, plugin

**Skill Repo**:
A git repository laid out so the `skills` CLI can discover and install its Skills (`skills/<name>/SKILL.md`).
_Avoid_: package, library

**Install name**:
The name a Skill is installed and addressed under; fixed by the Skill's directory name inside the Skill Repo.

### ticket-loop

Full vocabulary in [skills/ticket-loop/SKILL.md](skills/ticket-loop/SKILL.md); these two needed pinning down:

**Session**:
The role of an isolated worker executing one Ticket. A role, not a technology — any parallel-worker mechanism an agent offers can play it.
_Avoid_: sub-agent, subprocess (implementation choices, not the concept)

**Supervisor**:
The agent running the loop: schedules Sessions, owns every Status write, gates and merges their output.
_Avoid_: orchestrator, main agent
