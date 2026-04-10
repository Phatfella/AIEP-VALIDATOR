---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Audit Integrity

## Requirement

Every operation in the validator module MUST produce an audit trail entry. Absence of an audit entry is a protocol violation equivalent to a canonical principle breach.

## Audit Entry Structure

```json
{
  "audit_id": "<uuid>",
  "module": "validator",
  "operation": "<string>",
  "record_id": "<uuid>",
  "context_id": "<uuid>",
  "input_hash": "<sha256>",
  "output_hash": "<sha256>",
  "signature": "<ed25519>",
  "signed_by": "<key_id>",
  "timestamp": "<iso8601>",
  "hardware_attested": true,
  "tee_attested": false
}
```

## Integrity Properties

1. **Immutability** — Audit entries MUST NOT be deleted or modified once written
2. **Completeness** — Every state transition produces an entry
3. **Verifiability** — Any third party can verify the signature chain using the public AIEP verification key
4. **Hardware attestation** — Entries include attestation from the hardware governance layer where available

## Audit Chain Verification

To verify the validator audit chain for a context:

1. Retrieve all entries for the `context_id` ordered by `timestamp`
2. Verify each entry's `signature` against the published AIEP signing key
3. Verify `input_hash` of each entry matches `output_hash` of the prior entry
4. Confirm `hardware_attested: true` on all entries (or `tee_attested: true` for cloud deployments)
5. Confirm state transitions follow the valid state machine (see `state-machines.md`)

## Violation Handling

If an audit gap is detected:

| Gap Type | Response |
|----------|----------|
| Missing entry | Flag as AUDIT_INTEGRITY_FAILURE — record is invalid |
| Signature mismatch | Flag as SIGNATURE_INVALID — record cannot be trusted |
| Hash chain break | Flag as CHAIN_BREAK — all subsequent records suspect |
| Hardware attestation missing | Flag as ATTESTATION_MISSING — acceptable only for TEE deployments |

## Patent Reference

P01R (Core Protocol)
