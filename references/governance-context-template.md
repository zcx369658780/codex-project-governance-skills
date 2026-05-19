# Governance Context Template

Use this template for a repository-level agent instruction file.

```md
# Agent Instructions for sample-repo

## Purpose

This repository uses repo-local instructions and documentation as the shared source for coding agents.

## Startup Routine

Before editing:

1. Read this file.
2. Read the current task or issue.
3. Read the current handoff or status document, if present.
4. Run:
   - `git branch --show-current`
   - `git rev-parse HEAD`
   - `git status --short --untracked-files=all`

Stop if the worktree is dirty unless dirty-worktree handling is the task.

## Safety Gates

The following require explicit human authorization:

- Production deployment.
- Database migration, restore, or destructive data operation.
- Secret or credential access.
- Release version changes.
- External service write operations.

## Commit Rules

- One commit equals one topic.
- Stage explicit files only.
- Do not use `git add .` or `git add -A`.
- Report verification before requesting acceptance.
```
