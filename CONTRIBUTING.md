# Contributing to AIEP Validator

Thank you for your interest in the Architected Instruction and Evidence Protocol.
AIEP Validator is a **specification-only repository** — it contains no executable code.
All content is Markdown documenting the Instruction & Evidence Validation specification.

## Getting Started

No build step required. Clone the repository and view `.md` files directly.

```bash
git clone https://github.com/Phatfella/AIEP-VALIDATOR.git
```

## Contribution Guidelines

### Content Standards
- All specification files use lowercase, hyphen-separated filenames (e.g., `audit-integrity.md`).
- Do not introduce executable code, build scripts, or compiled artefacts.
- Each document should begin with a `# Title` heading followed by a brief summary paragraph.
- `open-questions.md` is the living register for unresolved issues — add entries there rather
  than leaving inline TODO comments in other documents.

### Commit Conventions
```
spec: short description (max 72 chars)
fix:  short description
docs: short description
```

### Pull Requests
1. Fork the repository and create a topic branch.
2. Ensure all filenames follow the `lowercase-hyphenated.md` convention.
3. Open a pull request against `main` with a clear description of the specification change.
4. Reference the relevant AIEP specification section (§[XXXX]) where applicable.

### Filing Issues
- Specification ambiguities: open an issue referencing the relevant document and section.
- Factual errors: open an issue with the proposed correction and rationale.

## Governance
All content is governed by the AIEP GENOME kernel.
LOCKFILE_VERSION: 1.0.0 | FC: v1.0.0 | Schema: v2.0.0.

SPDX-License-Identifier: Apache-2.0
© 2025–2026 Neil Grassby. All rights reserved.
