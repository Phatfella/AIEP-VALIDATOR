---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Data Models

## Core Types

### ValidatorContext

```typescript
interface ValidatorContext {
  context_id: string;
  version: string;
  created_at: string;
  evidence_refs: string[];
  classification: 'private-restricted' | 'private-internal' | 'public-approved';
}
```

### ValidatorRecord

```typescript
interface ValidatorRecord {
  record_id: string;
  context_id: string;
  payload: ValidatorResult;
  signature: string;
  signed_by: string;
  timestamp: string;
  hardware_attested: boolean;
}
```

### ValidatorResult

```typescript
interface ValidatorResult {
  status: 'success' | 'rejected' | 'suspended';
  confidence?: number;         // [0.0, 1.0] where applicable
  evidence_hash: string;       // SHA-256 of all evidence_refs combined
  metadata: Record<string, unknown>;
}
```

## Validation Rules

- `context_id` must be a UUID v4
- `evidence_refs` must all resolve in the shared evidence store (minimum 1)
- `signature` must be Ed25519 over canonical JSON of payload
- `timestamp` must be ISO 8601
- `hardware_attested` must reflect true hardware or TEE attestation status

## Patent Reference

P01R (Core Protocol)
