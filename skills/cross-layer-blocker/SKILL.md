---
name: cross-layer-blocker
description: Stop blind fixes and produce a blocker report when an issue may cross UI, backend, data, environment, release, or integration boundaries. Use when local patches are risky or the real layer of failure is unclear.
---

# Cross-Layer Blocker

## When to use

- A bug resists a local fix.
- The symptom may involve multiple layers.
- A proposed change might affect contracts, data truth, deployment, release, or protected surfaces.
- The next step needs human or architecture review.

## When not to use

- The bug is clearly local and low risk.
- The user asks for a simple read-only explanation.
- The requested action is already fully authorized and scoped.

## Inputs to inspect

- Symptom description.
- Recent diffs.
- Relevant logs or test failures that are safe to read.
- Interface or contract files.
- Deployment or release documentation only when sanitized and authorized.

## Required behavior

1. Stop broad patching.
2. Name the symptom.
3. Identify suspected layers.
4. List affected surfaces.
5. State the smallest safe next action.
6. Ask for authorization if the next action crosses a protected gate.

## Safety boundaries

- Do not probe production, staging, databases, or private networks without authorization.
- Do not read secrets or environment files.
- Do not change release logic, migrations, credentials, or deployment config to test a theory.
- Do not convert uncertainty into an implementation claim.

## Output format

- `Symptom`: observable behavior.
- `Suspected layers`: likely boundaries.
- `Evidence`: what supports the suspicion.
- `Blocked actions`: unsafe or unauthorized next steps.
- `Smallest safe next step`: proposed action.
- `Decision needed`: human or reviewer gate.

## Failure / stop conditions

- Evidence is insufficient to pick a safe layer.
- Further diagnosis requires a protected system or secret.
- A fix would exceed the approved scope.
- The requested next step needs separate authorization.
