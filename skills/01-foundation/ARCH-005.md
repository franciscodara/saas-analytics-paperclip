# ARCH-005 — Define environment isolation strategy

**Work mode:** plan
**Suggested owner:** Analytics Architect
**Dependencies:** ARCH-001

## Objective
Define local/staging/prod routing and IDs.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Environment matrix and guardrails documented.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
