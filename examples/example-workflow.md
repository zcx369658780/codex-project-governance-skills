# Example Workflow

Repository: `sample-repo`

Example tracker: `https://example.com/sample-repo/issues`

1. Human creates issue `TASK: add demo settings panel`.
2. Agent uses `project-start-readonly-audit`.
3. Agent confirms branch `feature/demo-settings` and clean worktree.
4. Agent uses `runtime-slice-boundary` for the approved UI slice.
5. Agent runs focused tests.
6. Agent uses `evidence-closeout`.
7. Human reviews the handoff and decides whether to accept.

No production deploy, database operation, release change, or secret access occurs in this workflow.
