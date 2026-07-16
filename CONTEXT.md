# Skills collection

Packaging and distribution of Talgarr's personal agent skills, extending the mattpocock/skills ecosystem. Each skill defines its own domain language in its `SKILL.md`; this glossary covers the shared packaging terms, plus per-skill terms that needed sharpening.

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

**Companion skill**:
A skill from the mattpocock/skills ecosystem that one of these skills invokes or presupposes (`/implement`, `/code-review`, `/setup-matt-pocock-skills`). Named in a skill's Requires section; not bundled here.

### supervise-implementation

Full vocabulary in [skills/supervise-implementation/SKILL.md](skills/supervise-implementation/SKILL.md); these needed pinning down:

**Ticket**:
The canonical unit of work the loop drives to completion, as produced by `/to-tickets`.
_Avoid_: task, story

**issue**:
A Ticket's tracker form — a GitHub/GitLab issue or a file in an issues directory. The representation, not the concept.

**Session**:
The role of an isolated worker executing one Ticket, played by a sub-agent. A role, not a technology.
_Avoid_: subprocess, worker thread

**Supervisor**:
The agent running the loop: schedules Sessions, owns every Ticket state write, gates and merges their output.
_Avoid_: orchestrator, main agent
