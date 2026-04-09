---
classification: private-restricted
version: 1.0.0
last-reviewed: 2026-03-09
owner: neil@phatfella.com
---

# Validator Module — Open Questions

## OQ-VALIDATOR-001: Calibration Baseline Storage

**Question:** Where is the calibration baseline referenced by validator stored? Module-local or shared module?

**Proposed answer:** Shared module. Calibration baselines are cross-module resources that should be versioned and managed centrally.

**Status:** Open

**Owner:** neil@phatfella.com

---

## OQ-VALIDATOR-002: Hardware Attestation on Cloud Platforms

**Question:** When deployed on cloud infrastructure without dedicated hardware governance chips, how is the hardware attestation requirement satisfied?

**Proposed answer:** Use cloud TEE (AMD SEV, Intel TDX, ARM TrustZone) attestation as a proxy. Mark entries as `hardware_attested: false, tee_attested: true`. This satisfies the patent claim interface until hardware governance chips are in production hardware.

**Status:** Open — needs legal review re: patent claim coverage in TEE-only deployments

**Owner:** neil@phatfella.com

---

## OQ-VALIDATOR-003: Cross-Version Replay

**Question:** If a context was processed under protocol v1.0.0 and we attempt to replay under v1.1.0, what is the expected behaviour?

**Proposed answer:** Replay must use the original protocol version. A version mismatch produces a `REPLAY_VERSION_MISMATCH` error rather than silently failing determinism.

**Status:** Open — needs to be formalised in versioning policy

**Owner:** neil@phatfella.com
