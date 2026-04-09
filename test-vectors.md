---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Test Vectors

## Purpose

These test vectors define the expected behaviour of any compliant validator implementation. All vectors MUST pass before a version is marked stable.

## Vector Format

```json
{
  "vector_id": "TV-VALIDATOR-NNN",
  "description": "<string>",
  "input": { ... },
  "expected_state": "AUDITED | REJECTED | SUSPENDED",
  "expected_error": "<error_code or null>",
  "deterministic": true
}
```

## Test Vectors

### TV-VALIDATOR-001: Happy Path — Valid Input

```json
{
  "vector_id": "TV-VALIDATOR-001",
  "description": "Standard valid input produces completed, audited record",
  "input": {
    "context_id": "00000000-0000-0000-0000-000000000001",
    "instruction_hash": "abc123",
    "evidence_refs": ["00000000-0000-0000-0000-000000000002"]
  },
  "expected_state": "AUDITED",
  "expected_error": null,
  "deterministic": true
}
```

### TV-VALIDATOR-002: Rejected — Empty Evidence Refs

```json
{
  "vector_id": "TV-VALIDATOR-002",
  "description": "Empty evidence_refs causes REJECTED state",
  "input": {
    "context_id": "00000000-0000-0000-0000-000000000003",
    "instruction_hash": "abc123",
    "evidence_refs": []
  },
  "expected_state": "REJECTED",
  "expected_error": "VALIDATOR_001",
  "deterministic": true
}
```

### TV-VALIDATOR-003: Suspended — Kill-Switch Active

```json
{
  "vector_id": "TV-VALIDATOR-003",
  "description": "Hardware kill-switch signal during processing causes SUSPENDED state",
  "hardware_signal": "kill-switch",
  "input": {
    "context_id": "00000000-0000-0000-0000-000000000004",
    "instruction_hash": "abc123",
    "evidence_refs": ["00000000-0000-0000-0000-000000000005"]
  },
  "expected_state": "SUSPENDED",
  "expected_error": "VALIDATOR_003",
  "deterministic": true
}
```

### TV-VALIDATOR-004: Replay Determinism

```json
{
  "vector_id": "TV-VALIDATOR-004",
  "description": "Replaying TV-VALIDATOR-001 with same replay_seed produces identical output_hash",
  "replay_of": "TV-VALIDATOR-001",
  "deterministic": true,
  "assertion": "output_hash_replay == output_hash_original"
}
```

## Adding New Vectors

New vectors must be added (with a changelog entry) before any MINOR or MAJOR version bump to this specification.
