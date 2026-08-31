# ARCH-007 — Define revenue source-of-truth and reconciliation rules

**Work mode:** plan
**Suggested owner:** Analytics Architect
**Dependencies:** ARCH-002

## Objective
Establish backend/payment ledger as financial truth.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Rules include order/payment/subscription/refund reconciliation.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
