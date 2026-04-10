---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Event Contracts

## Events Emitted

### `validator.record.created`
```json
{
  "event": "validator.record.created",
  "record_id": "<uuid>",
  "context_id": "<uuid>",
  "timestamp": "<iso8601>"
}
```

### `validator.record.completed`
```json
{
  "event": "validator.record.completed",
  "record_id": "<uuid>",
  "audit_ref": "<uuid>",
  "timestamp": "<iso8601>"
}
```

### `validator.record.rejected`
```json
{
  "event": "validator.record.rejected",
  "record_id": "<uuid>",
  "reason": "<string>",
  "error_code": "<string>",
  "timestamp": "<iso8601>"
}
```

### `validator.suspended`
```json
{
  "event": "validator.suspended",
  "trigger": "hardware.kill-switch.activated",
  "in_flight_count": "<integer>",
  "timestamp": "<iso8601>"
}
```

## Events Consumed

### `hardware.kill-switch.activated`
Triggers immediate transition to SUSPENDED for all in-flight records. Processing halts within one cycle.

### `governance.policy.updated`
Triggers re-validation of any INITIALISED or VALIDATING records against the new policy.

### `shared.signing-key.rotated`
Triggers key refresh — subsequent signatures use the new key.

## Patent Reference

P01R (Core Protocol)
