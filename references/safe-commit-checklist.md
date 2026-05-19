# Safe Commit Checklist

Before committing:

1. Run `git status --short --untracked-files=all`.
2. Run `git diff --stat`.
3. Run `git diff --name-only`.
4. Group files by topic.
5. Select one topic only.
6. Stage explicit file paths.
7. Show staged files with `git diff --cached --name-only`.
8. Confirm verification.
9. Commit with a message matching the selected topic.

Avoid:

- `git add .`
- `git add -A`
- repo-wide reset or restore
- deleting tracked files as cleanup
- mixing generated artifacts with source changes
