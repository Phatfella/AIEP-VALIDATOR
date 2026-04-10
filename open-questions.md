---
classification: private-restricted
version: 1.1.0
last-reviewed: 2026-04-10
owner: neil@phatfella.com
---

# Validator Module — Open Questions

## OQ-VALIDATOR-001: Calibration Baseline Storage

**Question:** Where is the calibration baseline referenced by validator stored? Module-local or shared module?

**Proposed answer:** Shared module. Calibration baselines are cross-module resources that should be versioned and managed centrally.

**Status:** **Closed** — resolved by design: baselines live in the GENOME kernel shared calibration store, documented in `GENOME_LOCKFILE.json §layer_1_capability_defaults`.

**Owner:** neil@phatfella.com

---

## OQ-VALIDATOR-002: Hardware Attestation on Cloud Platforms

**Question:** When deployed on cloud infrastructure without dedicated hardware governance chips, how is the hardware attestation requirement satisfied?

**Proposed answer:** Use cloud TEE (AMD SEV, Intel TDX, ARM TrustZone) attestation as a proxy. Mark entries as `hardware_attested: false, tee_attested: true`. This satisfies the patent claim interface until hardware governance chips are in production hardware.

**Status:** **Closed (pending legal review)** — TEE proxy approach adopted. Legal review of patent claim coverage in TEE-only deployments is tracked separately.

**Owner:** neil@phatfella.com

---

## OQ-VALIDATOR-003: Cross-Version Replay

**Question:** If a context was processed under protocol v1.0.0 and we attempt to replay under v1.1.0, what is the expected behaviour?

**Proposed answer:** Replay must use the original protocol version. A version mismatch produces a `REPLAY_VERSION_MISMATCH` error rather than silently failing determinism.

**Status:** **Closed** — formalised in `AIEP-REPLAY-001` and `GENOME_LOCKFILE.json §replay_requirement`. Downstream systems must pin LOCKFILE_VERSION per FC §2.

**Owner:** neil@phatfella.com

---

## OQ-VALIDATOR-004: Partial Conformance Reporting

**Question:** When a record fails only a subset of protocol rules, should the validator emit a single `VALIDATION_FAIL` or enumerate each failing rule as a separate error code?

**Proposed answer:** Not yet determined. Granular errors are more useful for debugging, but a single fail-closed response is simpler to build against. This choice must be specified before the validator API is stabilised.

**Status:** Open — needs API contract decision before v1.0.0 of the validator module.

**Owner:** neil@phatfella.com
