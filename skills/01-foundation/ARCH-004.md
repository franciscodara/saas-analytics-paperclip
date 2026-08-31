# ARCH-004 — Finalize privacy and sensitive-data boundaries

**Work mode:** plan
**Suggested owner:** Analytics Architect
**Dependencies:** ARCH-001

## Objective
Define data classes allowed in analytics/ad networks.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Privacy matrix documented, creator-platform special handling included.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
