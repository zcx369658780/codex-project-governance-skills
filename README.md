# Codex Project Governance Skills

Project Governance Skills is a small set of workflow skills for Codex and other coding agents working in long-running software projects.

These skills help agents start from repository context, keep implementation slices narrow, collect review evidence, handle dirty worktrees one topic at a time, and stop when a bug crosses architectural or operational boundaries.

Manual skill installation is the recommended path for v0.1. Plugin packaging is included as an experimental and optional convenience for users who want to inspect or adapt it, but this project does not claim inclusion in any official curated catalog.

## What This Is

- A project governance workflow pack for coding agents.
- A set of reusable, neutral skills for multi-turn development and handoff.
- A way to make agent behavior more explicit around scope, evidence, and safety gates.

## What This Is Not

- It does not replace a project owner, architect, maintainer, security reviewer, or product decision maker.
- It does not grant authorization for production deploys, database migrations, release changes, or security testing.
- It does not manage secrets, credentials, tokens, or user data.

## Good Fits

- Multi-round feature development.
- Long-context handoffs between sessions.
- Strict acceptance and evidence workflows.
- Single-topic commits.
- Cross-layer blocker management.
- Repositories that need clear read-only review before code changes.

## Poor Fits

- Direct production deployment.
- Database migration or restore operations.
- Secret, key, or credential management.
- Unauthorized security testing.
- Real user data handling.
- Emergency operations that require a human incident commander.

## Skills

| Skill | Purpose |
| --- | --- |
| `project-start-readonly-audit` | Start work by reading governance context, branch, HEAD, and worktree state before editing. |
| `runtime-slice-boundary` | Implement only a small approved slice with explicit allowed scope and verification. |
| `evidence-closeout` | Produce text-first evidence, checklist, and handoff after work is complete. |
| `dirty-worktree-single-topic` | Sort dirty files and prepare one confirmed theme at a time. |
| `cross-layer-blocker` | Stop blind patching when a problem may cross UI, backend, environment, data, or release boundaries. |

## Recommended Use

1. Install only the skills your project needs.
2. Add a repository-level governance file such as `AGENTS.md`.
3. Keep project-specific facts in your own private repository.
4. Use the templates in `references/` as starting points.
5. Keep public issues and examples sanitized.

## Privacy

Do not paste secrets, environment files, server addresses, production URLs, database credentials, customer data, or private business logic into public issues or skill prompts.
