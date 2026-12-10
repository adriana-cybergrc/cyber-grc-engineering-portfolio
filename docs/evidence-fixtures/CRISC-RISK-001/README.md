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
| [English canonical edition](CRISC-RISK-001_CR-001_Synthetic_Evidence_Pack_v0.2.8_EN.md) | English | v0.2.8 Corrected Candidate |
| [Brazilian Portuguese localized edition](CRISC-RISK-001_CR-001_Synthetic_Evidence_Pack_v0.2.8_PT-BR.md) | Brazilian Portuguese | v0.2.8 Corrected Candidate |

The English edition is canonical for repository documentation. The PT-BR source is retained as the localized edition. Both complete editions are included in this branch. The English text is a translation of the PT-BR v0.2.8 source; it must preserve the same identifiers, record values, relationships, status semantics, and inferential limitations, without strengthening or broadening any proposition. The final semantic-equivalence review remains a publication gate and must be completed before release.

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

## Status and release gates

Current artifact status: **Corrected Candidate**. This branch is a publication-preparation candidate, not a public release. The English canonical and PT-BR localized editions are both present. Publication state, owner approval, and calibration freeze are separate governance dimensions.

A public repository copy does not itself mean that the fixture has been approved for calibration. The exact version must receive explicit owner approval before it can be marked **FROZEN FOR CALIBRATION**. Any content change after approval requires a new version, a new integrity hash, and a new explicit decision.

## Reproduction and safe use

1. Read the complete fixture before interpreting individual records.
2. Preserve all identifiers and source-to-claim boundaries.
3. Do not add real organizational evidence or personal data to this public demonstration.
4. Record any derived interpretation with its supporting record and limitations.
5. Do not describe the fixture as audit evidence, an operational control environment, or a validated CRISC method.

See the portfolio's [standards and publication principles](../../PORTFOLIO_STANDARDS.md) for broader artifact governance requirements.
