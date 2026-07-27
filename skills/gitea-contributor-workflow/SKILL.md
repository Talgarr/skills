---
name: gitea-contributor-workflow
description: Contributor boundary for Gitea bot accounts. Use when an agent publishes changes in a protected Gitea repository, when the user configures project-scoped bot access, or when another skill needs the contribution process.
---

# Gitea Contributor Workflow

Hold the contributor boundary: perform code, issue, and pull-request work while leaving administration, approval, and merge authority to humans.

When provisioning or changing organization, team, bot, token, or branch-protection settings, follow the setup branch below. Otherwise, follow the contribution branch.

## Contribution Branch

### 1. Pin The Contract

Read:

- `AGENTS.md`
- `docs/agents/issue-tracker.md`
- `secretspec.toml`
- `git remote -v`
- Current branch, status, and recent history

Extract:

- Gitea API base URL
- Organization and repository
- HTTPS Git remote
- Bot username
- Token environment variable
- Protected/default branch
- Required reviewer and merger role

Treat repository documentation as authoritative. Surface conflicting or missing values instead of guessing.

Completion criterion: every concrete setting is known and agrees with the configured remote.

### 2. Prove The Boundary

Confirm the token exists without printing its value.

Use the API to verify:

- The authenticated account matches the documented bot.
- The target repository is accessible.
- Repository permissions report `admin: false`.
- `pull: true` is present.
- `push: true` is present when the task requires branch pushes.

Administration endpoints may return `403`; this is expected for a contributor and must not be bypassed.

If the repository moved, follow API redirects to its canonical identity and update `origin` only after confirming the destination.

Completion criterion: bot identity, repository identity, contributor permissions, and canonical HTTPS remote are proven.

### 3. Prepare A Task Branch

Inspect the worktree before changing branches. Preserve unrelated changes.

Fetch through HTTPS with transient credentials:

```sh
git -c credential.helper= \
  -c 'credential.helper=!f() { test "$1" = get && printf "%s\n" "username=<bot>" "password=$GITEA_TOKEN"; }; f' \
  fetch --prune origin
```

Use the documented token variable if it is not `GITEA_TOKEN`.

For new work, create a task-specific branch from `origin/<protected-branch>`.

If intended commits already exist locally on the protected branch, create the task branch at the current `HEAD` before publishing anything. Never push the protected branch.

If a task branch already exists, verify its base and continue on it.

Completion criterion: `HEAD` is on the intended task branch, the base is known, and no intended or unrelated work was lost.

### 4. Verify The Change

Complete the requested work and run the repository's relevant checks.

Before publication, inspect:

```sh
git status --short --branch
git diff --check
git diff
git log --oneline -10
```

Stage only intended files. Commit using the repository's established style.

Completion criterion: intended changes are committed, checks pass or failures are reported, and unrelated changes remain untouched.

### 5. Publish Through Review

Push the task branch over HTTPS using the transient credential helper.

Query open pull requests before creating one. Match both head and base branches so retries update the existing pull request rather than creating duplicates.

Create or update the pull request through the Gitea API. Include:

- Concise title
- Change summary
- Validation performed
- Known failures or residual risks
- Required human review and merge role

After publication, fetch the pull request and verify:

- It is open.
- Head and base branches are correct.
- Its head SHA matches the pushed commit.
- It is not merged.

Return the pull-request URL. Leave approval and merge to the documented human role.

Completion criterion: exactly one open pull request represents the pushed branch at its current SHA.

## Setup Branch

### 1. Define The Project Boundary

Record the organization, repository, project team, bot account, protected branch, required reviewer, and required merger.

Completion criterion: every setting has one concrete value.

### 2. Configure Organization Access

Create the repository under the organization. Create a project-specific team scoped only to that repository and add the bot to it.

Grant Code Write, Issues Write, and Pull Requests Write. Grant no Settings permission or unrelated repository units. Keep the bot outside organization owner and repository administrator roles.

Completion criterion: the bot reaches the intended repository only through its project team.

### 3. Configure The Token

Create the token under the bot account with `write:repository`, `write:issue`, and `read:user`. Add `read:organization` only when organization queries are required.

Gitea token scopes apply across the bot account. Team membership supplies the effective repository boundary.

Inject the token through the configured secret loader as `GITEA_TOKEN`. Store only its declaration in the repository:

```toml
[profiles.default]
GITEA_TOKEN = { description = "Gitea contributor token for code, issue, and pull-request operations.", required = true }
```

Completion criterion: the token identifies the bot and reaches only repositories exposed through its team memberships.

### 4. Protect The Branch

Configure the protected branch so direct and force pushes from the bot are rejected, changes require a pull request, and an administrator approves and merges each pull request.

Completion criterion: a maintainer has verified every protection invariant in Gitea.

### 5. Configure The Repository

Record the concrete repository identity, API URL, HTTPS remote, bot account, token variable, protected branch, and review policy in `AGENTS.md` and `docs/agents/issue-tracker.md`. Point remote Git and Gitea work to this skill instead of duplicating its process.

Completion criterion: repository instructions contain project facts and one pointer to this skill.

### 6. Validate Access

As the bot, verify its identity, `admin: false`, `pull: true`, `push: true`, non-protected branch pushes, issue operations, pull-request creation, and rejection from administration endpoints.

As an administrator, verify team scope, contributor permissions, protected-branch rules, and required administrator review and merge.

Completion criterion: every validation passes before automated work begins.

### 7. Revoke Access

Remove the bot from the project team to revoke repository access. Rotate or revoke its token if the credential may be compromised.

Completion criterion: repository metadata is no longer accessible to the bot after team removal.

## Contributor Guardrails

- Use HTTPS for Git and Gitea operations.
- Keep credentials transient and supplied through environment variables.
- Work through task branches and pull requests.
- Leave repository settings, organization settings, branch protection, approval, and merge operations to administrators.
- Report the exact missing scope or permission on `401`, `403`, or `404`.
- Preserve unexpected worktree changes.

Never print a token, place it in a URL, persist it through a credential helper, use a deploy key, push directly to a protected branch, force-push, approve your own work, or merge the pull request.
