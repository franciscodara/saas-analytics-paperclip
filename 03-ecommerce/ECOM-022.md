# ECOM-022 — Ecommerce post-deploy verification

**Work mode:** standard
**Suggested owner:** Analytics QA
**Dependencies:** ECOM-021

## Objective
Verify production events and reconciliation.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Criteria are product-specific and match the event catalog; evidence required.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
