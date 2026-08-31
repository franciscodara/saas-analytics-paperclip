# JOBS-017 — Jobs production deploy

**Work mode:** standard
**Suggested owner:** Release Engineer
**Dependencies:** JOBS-016

## Objective
Release.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Acceptance criteria are checked with evidence.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
