---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Replay Determinism

## Determinism Guarantee

All validator module operations are fully deterministic. Given the same inputs and the same protocol version, the module MUST produce bit-for-bit identical outputs.

## Replay Seed Format

```json
{
  "replay_seed": {
    "context_id": "<uuid>",
    "protocol_version": "1.0.0",
    "module": "validator",
    "input_hash": "<sha256>",
    "evidence_refs": ["<uuid>", "..."],
    "timestamp": "<iso8601>"
  }
}
```

## Replay Protocol

1. **Capture:** Record the `replay_seed` at the point of original processing
2. **Store:** Include `replay_seed` in the audit trail entry
3. **Replay:** Re-execute using the exact same `replay_seed` inputs and the same protocol version
4. **Verify:** Confirm `output_hash_replay == output_hash_original`

## Determinism Pass/Fail

```
PASS: output_hash_replay == output_hash_original
FAIL: output_hash mismatch — non-determinism detected, protocol violation
```

## Forbidden Non-Determinism Sources

The following are strictly forbidden in validator module implementations:

- Random number generation without a declared seed in the replay_seed
- System clock reads (use `timestamp` field from context object)
- External network calls during processing
- File system reads during processing (all inputs must be passed explicitly)
- Database reads during processing (use evidence_refs pre-loaded into context)
- Thread scheduling dependencies

## Cross-Version Replay

Replay across protocol versions is not supported. Replaying a v1.0.0 context under v1.1.0 produces a `REPLAY_VERSION_MISMATCH` error.

## Patent Reference

P01R (Core Protocol)
