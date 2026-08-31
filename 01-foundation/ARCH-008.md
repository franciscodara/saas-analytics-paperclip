# ARCH-008 — Define analytics naming lint rules

**Work mode:** standard
**Suggested owner:** Analytics Architect
**Dependencies:** ARCH-006

## Objective
Define automated naming checks.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Snake_case, reserved names, required fields and product_id validation documented.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
