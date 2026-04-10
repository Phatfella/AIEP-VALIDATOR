---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Formal Specification

## Version

`1.0.0` (pre-stable)

## Purpose

Protocol compliance validation — verifies all AIEP protocol rules are satisfied

## Normative Requirements

The following requirements are normative (MUST):

1. All operations MUST produce signed audit entries (Principle 2)
2. All operations MUST be deterministically replayable (Principle 1)
3. Hardware kill-switch signal MUST suspend all operations within one processing cycle (Principle 3)
4. Input validation MUST reject any input with empty or unresolvable evidence_refs
5. All outputs MUST carry an Ed25519 signature verifiable against the published AIEP signing key
6. Dissent signals MUST be registered when confidence falls below threshold (Principle 4)

## Informative Requirements

The following are informative (SHOULD):

1. Operations SHOULD complete within 100ms for primary embedded deployment
2. Audit entries SHOULD include hardware attestation where hardware governance chip is present
3. Replay seeds SHOULD be stored separately from audit entries for independent verification

## Compliance Gate

A validator implementation is compliant when:

- [ ] All normative requirements 1-6 satisfied
- [ ] All test vectors in `test-vectors.md` pass
- [ ] Audit chain verification passes for 100% of test operations
- [ ] Replay determinism test passes for all test vectors
- [ ] No external network calls during processing

## Patent Coverage

P01R (Core Protocol)

## Classification Note

`private-restricted` — This specification contains implementation details covered by trade secret protection (Piea runtime). The API contracts (`api-contracts.md`) may be promoted to `public-approved` for external integrators. This file must remain `private-restricted`.
