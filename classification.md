---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Classification Record

## Classification: `private-restricted`

This module is classified `private-restricted`. All files within this directory inherit this classification unless explicitly overridden per the classification standard.

## Rationale

The validator module contains:
- Implementation details covered by the Piea runtime trade secret
- Protocol interfaces covered by patent applications: P01R (Core Protocol)
- Internal architectural decisions not for public disclosure

## What May Be Promoted

The following files MAY be promoted to `public-approved` after patent counsel review:
- `api-contracts.md` — the public-facing interface (with Piea internals removed)
- `data-models.md` — the public-facing type definitions (with internal fields stripped)

The following files MUST REMAIN `private-restricted` indefinitely:
- `module-spec.md` — contains trade secret implementation detail
- `architecture.md` — contains internal component topology
- `audit-integrity.md` — contains internal audit structure details

## Patent References

P01R (Core Protocol)

## Review History

| Date | Reviewer | Outcome |
|------|----------|---------|
| 2026-03-09 | neil@phatfella.com | Initial classification: private-restricted |
