# CRISC-RISK-001 — Synthetic Evidence Fixture

This directory contains a controlled, fictional evidence fixture designed to support a technical demonstration of evidence traceability and bounded interpretation in a CRISC-oriented cyber risk assessment scenario.

## Purpose

The fixture allows a reviewer to examine how a small set of synthetic governance obligations, control-requirement mappings, responsibility records, review entries, action records, and evidence limitations can be represented and traced. It is a documentary test artifact, not an operational system.

## What this artifact is — and is not

- **It is** a synthetic demonstration fixture with stable identifiers, explicit provenance, cross-references, and deliberately preserved ambiguities.
- **It is not** audit evidence, an actual organizational risk register, evidence of a real incident, proof that a control has been implemented, or the result of an assessment of a real organization.
- **It is not** a validated CRISC methodology, an ISACA-endorsed instrument, a certification, or a claim of conformity with any standard or framework.
- **It does not** assign risk scores, accept risk, recommend risk acceptance, or establish control design or operating effectiveness.

All organization names, source identifiers, obligation records, control requirements, parties, review events, and action records in the fixture are fictional and synthetic. No real company, legal instrument, contract, production system, or source document is represented.

## Files and language policy

| File | Language | Role |
|---|---|---|
| [English canonical edition](CRISC-RISK-001_CR-001_Synthetic_Evidence_Pack_v0.2.8_EN.md) | English | v0.2.8 frozen calibration baseline |
| [Brazilian Portuguese localized edition](CRISC-RISK-001_CR-001_Synthetic_Evidence_Pack_v0.2.8_PT-BR.md) | Brazilian Portuguese | v0.2.8 frozen calibration baseline |
| [Calibration freeze record](CALIBRATION_FREEZE_RECORD_v0.2.8.md) | English | Governance decision, scope, and SHA-256 integrity identifiers |

The English edition is canonical for repository documentation. The PT-BR source is retained as the localized edition. Both editions are frozen together as one calibration baseline. The freeze record identifies the exact distributed file contents by SHA-256.

## Interpretation constraints

The fixture deliberately distinguishes:

- an obligation record from a validated interpretation of an obligation;
- a documented mapping from implementation of a control;
- an owner value from formal accountability;
- a recorded review event from periodicity or review effectiveness;
- an action status of `Closed` from implemented or independently verified remediation;
- absence of records in this fixture from evidence that no event occurred.

Where the records do not support a defensible conclusion, `NOT ASSESSED` remains an admissible outcome. Do not reconcile conflicting or unlinked records by assumption.

## References and relationship to standards

The references in [REFERENCES.md](REFERENCES.md) provide public context for risk governance, cybersecurity risk assessment, information security management, AI management systems, and the CRISC credential. Their inclusion does **not** establish that this fixture conforms to, implements, or has been assessed against those sources.

NIST publications are guidance and reference material. ISO standards are copyrighted standards whose full requirements must be consulted from authorized sources. ISACA's CRISC page describes a professional credential; the fixture's use of a CRISC-oriented label does not imply ISACA endorsement, certification, or validation.

## Status and calibration freeze

Current governance state: **FROZEN FOR CALIBRATION** for the exact v0.2.8 English canonical and PT-BR localized files. The freeze was explicitly authorized by the package owner on 2026-12-10 after publication of the exact version. See [CALIBRATION_FREEZE_RECORD_v0.2.8.md](CALIBRATION_FREEZE_RECORD_v0.2.8.md) for the frozen file hashes, decision basis, scope, and change-control requirements.

The phrase `Corrected Candidate` retained inside the fixture files is the artifact's historical content classification; it does not override the later governance decision freezing those exact file bytes. The freeze does not extend to the broader CRISC-RISK-001 method, scoring anchors, or institutional risk appetite.

Calibration execution has **not started**. The freeze establishes a stable input baseline; it does not claim that assessor responses have been collected, agreement has been measured, or calibration criteria have been met.

Any change to either frozen fixture edition requires a new version, new integrity hashes, a changelog entry, and a new explicit owner approval before freezing. Do not edit the v0.2.8 files in place.

## Reproduction and safe use

1. Read the complete fixture before interpreting individual records.
2. Preserve all identifiers and source-to-claim boundaries.
3. Distribute the exact frozen editions and retain the associated integrity identifiers.
4. Do not add real organizational evidence or personal data to this public demonstration.
5. Record any derived interpretation with its supporting record and limitations.
6. Do not describe the fixture as audit evidence, an operational control environment, or a validated CRISC method.

See the portfolio's [standards and publication principles](../../PORTFOLIO_STANDARDS.md) for broader artifact governance requirements.
