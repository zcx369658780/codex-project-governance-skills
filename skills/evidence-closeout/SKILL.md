---
name: evidence-closeout
description: Close out completed work with text-first evidence, regression notes, and a handoff package. Use after implementation or documentation work is complete and the project needs acceptance evidence without overclaiming unverified behavior.
---

# Evidence Closeout

## When to use

- Implementation is complete and needs acceptance evidence.
- A reviewer needs a concise handoff.
- The project uses evidence indexes, regression checklists, or acceptance gates.

## When not to use

- Work has not been implemented.
- Verification was not run and the user only wants a plan.
- Evidence would require reading secrets, private user data, or production systems without authorization.

## Inputs to inspect

- Changed files and diff summary.
- Test output or command results.
- Existing handoff and evidence templates.
- Screenshots or logs only when already authorized and sanitized.

## Required behavior

1. Summarize what changed.
2. Record verification actually performed.
3. Separate evidence from claims.
4. Note what was not verified.
5. Keep one primary handoff entry and supporting evidence references.
6. Preserve observations without inflating them into blockers.

## Safety boundaries

- Do not use old screenshots or logs as current evidence.
- Do not publish private screenshots, raw UI dumps, credentials, production URLs, or user data.
- Do not claim production readiness, final acceptance, or deploy success unless explicitly verified and accepted.

## Output format

- `Summary`: what changed.
- `Evidence`: commands, checks, or artifacts.
- `Regression checklist`: pass/fail/not run.
- `Not verified`: explicit gaps.
- `Handoff`: next safe gate.

## Failure / stop conditions

- No reliable evidence exists.
- Evidence contains sensitive data that cannot be sanitized.
- The requested claim exceeds the available verification.
- The next gate requires authorization.
