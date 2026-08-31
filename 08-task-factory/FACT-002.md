# FACT-002 — Define Task Factory generation template

**Work mode:** standard
**Suggested owner:** Analytics Architect
**Dependencies:** FACT-001

## Objective
Generate onboarding tasks from product spec.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Templates/generator are documented and can onboard a new product without altering core contracts.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
