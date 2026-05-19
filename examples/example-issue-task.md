# TASK: add demo settings panel

Example issue: `https://example.com/sample-repo/issues/123`

Follow repository instructions. This is a runtime task with narrow scope.

## Goal

Add a local-only demo settings panel to `demo-app`.

## Baseline

- Branch: `feature/demo-settings`
- Version: `v0.1.0`
- Worktree: expected clean

## Allowed Scope

- `src/settings/DemoSettingsPanel.tsx`
- `src/settings/DemoSettingsPanel.test.tsx`

## Forbidden Scope

- No production deploy.
- No database changes.
- No secret access.
- No release metadata changes.

## Validation

- `npm test -- DemoSettingsPanel`
- `npm run lint`

## Commit Policy

Prepare one local commit only after showing staged files.

## Final Report

- Branch and HEAD.
- Changed files.
- Checks run.
- Not done.
- Next gate.
