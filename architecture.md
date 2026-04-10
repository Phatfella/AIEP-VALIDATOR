---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Architecture

## Overview

The validator module is a stateless computation layer. It accepts a reasoning context and produces outputs with full audit trail entries. It has no persistent state; it writes to the shared audit trail.

## Components

```
+--------------------------------------------------+
|            Validator Module              |
|                                                  |
|  +--------------+   +------------------------+  |
|  | Input        |   | Core Engine            |  |
|  | Validator    |-->| (P01R (Core Protocol)...) |  |
|  +--------------+   +----------+-------------+  |
|                                |                 |
|  +-----------------------------v-------------+  |
|  |         Output Builder                    |  |
|  |  result / confidence / record_id          |  |
|  +-----------------------------+-------------+  |
|                                |                 |
|  +-----------------------------v-------------+  |
|  |         Audit Emit                        |  |
|  |  Signs output -> audit trail write        |  |
|  +-------------------------------------------+  |
+--------------------------------------------------+
```

## Inputs

- Context object (see `data-models.md`)
- Evidence refs (required, minimum 1)
- Optional: dissent signals, calibration baseline

## Outputs

- Module-specific result record
- Signed audit entry — written to shared audit trail

## Dependencies

- Shared: `evidence-chain`, `signing-primitives`, `audit-emit`
- Patent interface: P01R (Core Protocol)

## Design Constraints

1. Must be deterministic given same inputs (Canonical Principle 1)
2. Must produce a signed evidence entry for every operation (Canonical Principle 2)
3. Hardware kill-switch bypasses this module instantaneously (Canonical Principle 3)
