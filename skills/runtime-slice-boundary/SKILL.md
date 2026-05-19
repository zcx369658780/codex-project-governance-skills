---
name: runtime-slice-boundary
description: Keep implementation to the smallest approved runtime or UI slice. Use when Codex is authorized to change code but must preserve contracts, protected surfaces, release logic, source-of-record behavior, and unrelated files.
---

# Runtime Slice Boundary

## When to use

- A concrete runtime, UI, or tooling slice has been approved.
- The implementation must be narrow and low regression.
- The task names allowed files, modules, or behavior.

## When not to use

- The task is planning-only or read-only.
- The task requires production deployment, database migration, or release-chain changes.
- The root cause is unclear and may cross multiple layers.

## Inputs to inspect

- Task scope and allowed files.
- Existing implementation patterns near the target files.
- Relevant tests.
- Current worktree status.
- Any protected-surface or contract documents in the repository.

## Required behavior

1. State the exact slice being implemented.
2. State files or modules in scope.
3. State what must not change.
4. Implement the smallest useful change.
5. Add or update focused tests when risk justifies it.
6. Run targeted verification.
7. Hand off to evidence closeout when stable.

## Safety boundaries

- Do not widen scope to adjacent features.
- Do not alter data contracts, release logic, credentials, or environment configuration unless explicitly authorized.
- Do not claim verification passed unless commands actually ran.
- Do not modify unrelated files.

## Output format

- `Slice`: one-sentence scope.
- `Changed files`: explicit paths.
- `Verification`: commands run and results.
- `Not done`: boundaries preserved.
- `Residual risk`: remaining concerns.

## Failure / stop conditions

- The slice touches unapproved contracts, source-of-record behavior, release logic, or environment boundaries.
- Tests require forbidden external systems.
- A safe minimal change cannot be identified.
- Worktree changes from another source conflict with the slice.
