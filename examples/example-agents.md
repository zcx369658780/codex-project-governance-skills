# Agent Instructions for demo-app

Example project page: `https://example.com/sample-repo`

## Startup

Before changing files:

- Read this file.
- Read `docs/current-status.md` if it exists.
- Run `git branch --show-current`.
- Run `git rev-parse HEAD`.
- Run `git status --short --untracked-files=all`.

## Boundaries

Do not access secrets, production systems, databases, release credentials, or real user data.

## Commit Policy

Use one commit per topic. Stage explicit paths only.

## Acceptance

Report what was verified, what was not verified, and the next gate.
