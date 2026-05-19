---
name: project-start-readonly-audit
description: Start a coding-agent task with a read-only governance audit before editing. Use when beginning a new issue, version, feature, or handoff-driven task and the agent must inspect project instructions, current branch, HEAD, and worktree state before deciding whether implementation is allowed.
---

# Project Start Read-Only Audit

## When to use

- A new issue, feature, version, or handoff task begins.
- The repository has governance files, acceptance gates, or strict commit rules.
- The user asks for implementation but the allowed scope is not yet confirmed.

## When not to use

- The user asks a small factual question that does not require repository state.
- The user explicitly asks only for a code review of already supplied content.
- The task is an emergency production operation requiring a human incident process.

## Inputs to inspect

- Repository governance file, for example `AGENTS.md`.
- Current plan or task document, if present.
- Current handoff or status document, if present.
- `git branch --show-current`.
- `git rev-parse HEAD`.
- `git status --short --untracked-files=all`.

## Required behavior

1. Read the available governance and task context.
2. Report current branch, HEAD, and dirty/clean state.
3. Identify allowed scope, forbidden scope, non-goals, and verification expectations.
4. If the worktree is dirty, stop unless the task is explicitly dirty-worktree handling.
5. Do not edit files during the audit.

## Safety boundaries

- Do not read secrets, `.env` files, private keys, cookies, or credentials.
- Do not run production, staging, database, release, or destructive commands.
- Do not stage, commit, push, or create remote repositories.

## Output format

- `Context read`: files or sources inspected.
- `Baseline`: branch, HEAD, worktree state.
- `Allowed scope`: concrete permitted work.
- `Forbidden scope`: explicit boundaries.
- `Next action`: implement, ask for clarification, or stop.

## Failure / stop conditions

- Governance files conflict with the user request.
- Worktree is dirty and dirty handling is not the task.
- Required scope is ambiguous.
- The task requests a high-risk operation without explicit authorization.
