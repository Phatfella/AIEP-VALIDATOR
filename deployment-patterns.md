---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Deployment Patterns

## Pattern 1: Embedded (Primary Production)

The validator module runs in-process with the Piea runtime. This is the primary production pattern.

- No network hops between module and runtime
- Hardware kill-switch signal delivered directly via CPU interrupt
- Audit trail writes are synchronous

**Configuration:**
```yaml
module: validator
version: 1.0.0
deployment_pattern: embedded
audit_mode: synchronous
hardware_signal_path: /dev/aiep-governance
```

## Pattern 2: Sidecar (Containerised)

For containerised deployments, the validator module can run as a sidecar container.

- Communicates via local Unix socket (no external network)
- Hardware kill-switch signal forwarded from host agent
- Audit trail writes are async with flush guarantee before container shutdown

**Configuration:**
```yaml
module: validator
version: 1.0.0
deployment_pattern: sidecar
socket_path: /var/run/aiep/validator.sock
audit_mode: async_flush
```

## Pattern 3: Standalone Validator (Open-Source Safe)

The validator-only interface of the validator module can be deployed standalone for protocol compliance checking.

- Stateless, read-only
- No Piea runtime dependency
- Safe for public distribution under Apache 2.0
- Does NOT expose implementation internals

## What Is Never Deployed Publicly

- The full module implementation (Piea trade secret)
- The signing key material
- The internal decision logic

## Patent Reference

P01R (Core Protocol)
