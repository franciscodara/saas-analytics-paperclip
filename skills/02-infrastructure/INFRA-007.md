# INFRA-007 — Configure TikTok Business/Pixel access pattern

**Work mode:** standard
**Suggested owner:** Tracking Engineer
**Dependencies:** ARCH-004

## Objective
Document pixel/Events API ownership and access.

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
