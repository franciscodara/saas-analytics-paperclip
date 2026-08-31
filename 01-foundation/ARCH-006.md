# ARCH-006 — Create canonical event catalog

**Work mode:** standard
**Suggested owner:** Analytics Architect
**Dependencies:** ARCH-001

## Objective
Create machine-readable/human-readable catalog.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Core events include auth, commerce, subscription, search and engagement.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
