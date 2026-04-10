---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — API Contracts

## Operation: `validator.process`

### Request

```typescript
interface ValidatorRequest {
  context_id: string;          // Unique ID for this reasoning context
  instruction_hash: string;    // SHA-256 of the instruction being evaluated
  evidence_refs: string[];     // Array of evidence chain reference IDs (min 1)
  classification: 'private-restricted' | 'private-internal' | 'public-approved';
}
```

### Response

```typescript
interface ValidatorResponse {
  record_id: string;           // Unique record ID (UUID v4)
  context_id: string;          // Echo of request context_id
  result: ValidatorResult;           // Module-specific result (see data-models.md)
  signature: string;           // Ed25519 signature of result
  signed_by: string;           // Key ID used to sign
  audit_ref: string;           // Reference to audit trail entry
  computed_at: string;         // ISO 8601 timestamp
}
```

## Error Codes

| Code | Meaning |
|------|---------|
| `VALIDATOR_001` | Empty or invalid evidence_refs |
| `VALIDATOR_002` | Instruction hash mismatch |
| `VALIDATOR_003` | Hardware kill-switch active — processing suspended |
| `VALIDATOR_004` | Signing key unavailable |
| `VALIDATOR_005` | Context ID already processed (idempotency guard) |

## Versioning

This contract is at `v1.0.0`. Breaking changes require a MAJOR bump and a migration entry in `04_schemas/migrations/`.

## Patent Reference

P01R (Core Protocol)
