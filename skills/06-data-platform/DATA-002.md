# DATA-002 — Create raw event ingestion schema

**Work mode:** standard
**Suggested owner:** Data Engineer
**Dependencies:** INFRA-012, ARCH-001

## Objective
Ingest canonical events.

## Scope
Execute only the stated objective. Do not broaden scope.

## Acceptance criteria
Models are reproducible, tested and documented.

## Evidence required
Attach concise evidence in the Paperclip task: files changed, commands/tests run, screenshots or console evidence where relevant, and any configuration identifiers that are safe to expose.

## Guardrails
- Do not expose secrets.
- Do not silently change core event semantics.
- Do not deploy to production unless explicitly in scope.
- Report blockers with exact missing dependency or access.
