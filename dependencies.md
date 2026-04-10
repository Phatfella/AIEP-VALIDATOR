---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Dependencies

## Upstream Dependencies (modules this module consumes)

| Module | Version | Interface | Reason |
|--------|---------|-----------|--------|
| shared | ^1.0.0 | `signing-primitives` | Ed25519 signing of output records |
| shared | ^1.0.0 | `evidence-chain` | Evidence chain construction and validation |
| shared | ^1.0.0 | `audit-emit` | Synchronous audit trail writes |

## Downstream Dependents (modules that consume this module)

To be populated as cross-module integration is built out.

## External Dependencies

None. All AIEP core protocol modules have zero external runtime dependencies. This is a hard constraint — no npm/pip/crates packages in the protocol implementation layer.

## Patent Interface Dependencies

| Patent | Claims Used | Version Locked |
|--------|-------------|----------------|
| P01R (Core Protocol) | Core interface | Yes — breaking changes forbidden |

## Dependency Policy

1. No external third-party packages in core protocol modules
2. `shared` module is the only cross-module dependency allowed in v1.x
3. Circular dependencies are forbidden
4. All dependency versions must be pinned (no ranges in production builds)
5. Any new dependency requires owner sign-off and a changelog entry
