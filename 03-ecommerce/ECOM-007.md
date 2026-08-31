# ECOM-007 — Implement payment_success server event

**Work mode:** standard
**Suggested owner:** Tracking Engineer
**Dependencies:** INFRA-012

## Objective
Emit idempotent purchase success from backend/payment truth.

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
