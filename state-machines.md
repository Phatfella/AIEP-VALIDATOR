---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — State Machines

## Primary State Machine: ValidatorLifecycle

```
INITIALISED
    |
    v
VALIDATING --(validation failure)--> REJECTED
    |
    v
PROCESSING
    |
    +--(hardware kill-switch)--> SUSPENDED
    |
    v
COMPLETED
    |
    v
AUDITED (terminal state)
```

## States

| State | Description |
|-------|-------------|
| INITIALISED | Record created, awaiting validation |
| VALIDATING | Input validation in progress |
| REJECTED | Validation failed — record is terminal, reason logged |
| PROCESSING | Core module logic executing |
| SUSPENDED | Hardware governance signal received — all processing halted |
| COMPLETED | Processing complete, awaiting audit write |
| AUDITED | Audit trail entry written — terminal state |

## Transitions

| From | To | Trigger |
|------|----|---------|
| INITIALISED | VALIDATING | record.validate() called |
| VALIDATING | REJECTED | Validation rule failure |
| VALIDATING | PROCESSING | All rules pass |
| PROCESSING | SUSPENDED | Hardware kill-switch signal |
| PROCESSING | COMPLETED | Processing logic returns successfully |
| COMPLETED | AUDITED | Audit emit succeeds |

## Event Emissions Per Transition

| Transition | Event Emitted |
|------------|---------------|
| -> REJECTED | `validator.record.rejected` |
| -> COMPLETED | `validator.record.completed` |
| -> SUSPENDED | `validator.suspended` |
| -> AUDITED | `validator.record.audited` |

## Patent Reference

P01R (Core Protocol)
