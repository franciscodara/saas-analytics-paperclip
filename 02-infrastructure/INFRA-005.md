# INFRA-005 — Configure PostHog environments and ingestion keys

**Work mode:** standard
**Suggested owner:** Tracking Engineer
**Dependencies:** INFRA-004

## Objective
Prepare local/staging/prod safely.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Implementation/configuration is isolated and documented; no production changes.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
