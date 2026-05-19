---
name: dirty-worktree-single-topic
description: Organize a dirty git worktree into safe single-topic buckets before staging or committing. Use when `git status` is non-empty and the user asks Codex to prepare, review, or commit changes without mixing unrelated work.
---

# Dirty Worktree Single Topic

## When to use

- `git status --short` is non-empty.
- The user asks to prepare a commit or clean up a dirty worktree.
- Multiple changed files may belong to different themes.

## When not to use

- The worktree is clean.
- The user only asks for read-only inventory and forbids staging.
- The user asks for a destructive reset without explicit confirmation.

## Inputs to inspect

- `git status --short --untracked-files=all`.
- `git diff --stat`.
- `git diff --name-only`.
- Target task or commit theme.
- Relevant diffs for files in the proposed theme.

## Required behavior

1. Classify dirty files into small topic buckets.
2. Pick only one confirmed topic.
3. Stage explicit file paths only after user confirmation if required by project rules.
4. Show staged files before commit.
5. Use one commit for one topic.
6. Leave unrelated files untouched.

## Safety boundaries

- Do not run `git add .` or `git add -A`.
- Do not run repo-wide restore, reset, clean, or checkout.
- Do not delete tracked files as cleanup unless explicitly authorized.
- Do not stash unless the user explicitly asks for it.

## Output format

- `Buckets`: topic groups and files.
- `Selected topic`: one theme.
- `Staged files`: explicit list, if staging occurs.
- `Excluded files`: dirty files left untouched.
- `Proposed commit message`: if commit is requested.
- `Status`: final worktree summary.

## Failure / stop conditions

- Dirty files cannot be safely classified.
- The selected topic mixes unrelated changes.
- Untracked files may contain secrets or generated artifacts.
- The user has not authorized staging or commit where required.
