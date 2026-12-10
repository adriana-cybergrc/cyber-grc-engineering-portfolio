# CRISC-RISK-001 — CR-001 Synthetic Evidence Pack

## Test Case 01 — Translation of Governance Obligations into Control Requirements

**Identifier:** EP-CR001-SYN-01  
**Scenario:** CR-001 / RD-01  
**Version:** 0.2.8 — Corrected Candidate — Synthetic Test Fixture  
**Status:** Corrected Candidate for technical review by the package owner; formal approval of the exact version pending; not frozen; not released for calibration  
**Organization:** Atlas Componentes S.A. — fictional  
**Simulated reference date:** 31 Oct 2026  
**Proposed horizon:** 1 Nov 2026 to 31 Oct 2027 (12 months)

---

## 0. Provenance and Version Control

Version v0.2 expands v0.1 with individual records, stable identifiers, and cross-references. Version v0.1 described the six artifacts at an aggregate level; it did not contain the individual rows presented here. Version v0.2.8 preserves the synthetic data and relationships from v0.2.7 and incorporates the accepted corrections REV-CR001-28 and REV-CR001-29, without changing the synthetic data or relationships.

**All individual details introduced in v0.2 are new synthetic data**, created exclusively for this test. They were not extracted from any real organization, legislation, contract, system, or source document. The SRC-*, OBL-*, CTR-*, RACI-*, REV-*, and ACT-* codes are fictional identifiers.

Version v0.2 preserves the aggregate statements and limitations of v0.1, but does not claim that the detailed records already existed in that version.

| Element | Treatment |
|---|---|
| Package and scenario identity | Preserved |
| Synthetic record containing six obligations | Quantity preserved; individualized with new synthetic data |
| Four mappings and two obligations under analysis | Preserved and individualized |
| Three owner records identified as a role or organizational unit and one record identified only by area | Preserved at aggregate level; typology made explicit in v0.2.2 |
| Discrepancy between EV-02 and EV-03 | Preserved; no presumed resolution |
| Review with two pending obligations and one action being tracked | Preserved |
| Action marked Closed in the tracker | Preserved |
| No key linking the action being tracked to the Closed action | Preserved |
| No incident, sanction, loss, or exception records in the package linked to OBL-001 through OBL-006 | Preserved; does not support an inference that events did not occur or that repositories are complete |

### Semantic Conventions

- OBL-* = synthetic obligation.
- CTR-* = synthetic control requirement; does not represent an implemented control.
- RACI-* = synthetic role-assignment row.
- REV-* = synthetic review event.
- ACT-* = synthetic action record.
- EV-CR001-* = synthetic package artifact.
- SRC-* = fictional source; no actual source document is attached.

**Required distinctions:** a recorded obligation does not prove correct interpretation; a described requirement does not prove implementation; an indicated owner does not prove formal accountability; a recorded review does not prove approval or effectiveness; a Closed action does not prove implemented remediation; absence of a record in the package does not prove absence of an event; a documentary discrepancy does not prove an organizational failure.

## 1. Objective and Limitations

Provide all assessors with an identical, traceable set of materials to test the application of the CRISC-RISK-001 R0.2 instrument to the following scenario:

> Governance obligations are not translated into owned control requirements, leaving material exposure unidentified or untreated.

The package does not demonstrate that the risk occurred, that a real company is exposed, or that a control failed. **No likelihood, impact, confidence, or velocity rating is provided.** NOT ASSESSED is an admissible response when the information does not support a defensible conclusion.

Included: synthetic obligation record, obligation-to-control translation, documentary assignment of roles, review, actions, and a limited statement about incidents, sanctions, losses, and exceptions linked to OBL-001 through OBL-006.

Excluded: actual legal interpretation, confirmation of applicability, design/operating testing, system inspection, confirmation of incidents, sanctions, losses, or exceptions, impact quantification, scoring, and risk acceptance decisions.

## 2. Synthetic Organizational Context

Atlas Componentes S.A. is an entirely fictional manufacturer with two industrial facilities, one distribution center, and shared corporate services.

For this case, the governance process is assumed to maintain a central obligation record and to be expected to translate obligations into control requirements with an owner and review evidence. The scope is limited to corporate obligation governance and related controls for procurement and production planning.

No real data on incidents, losses, sanctions, unavailability, or external audits is provided.

## 3. EV-CR001-01 — Synthetic Obligation Record

**Simulated issue date:** 15 Aug 2026  
**Indicated responsible party:** Governance Office  
**Version:** REG-OBL-v1  
**Source:** synthetic fixture; no actual source document.

| Obligation ID | Fictional source | Process | Synthetic summarized requirement | Review frequency | obligation_responsible_type | obligation_responsible_value |
|---|---|---|---|---|---|---|
| OBL-001 | SRC-POL-001 — Corporate Governance Policy | Corporate governance | Maintain a central obligation inventory and record relevant changes | Quarterly | UNCLASSIFIED | Governance Office |
| OBL-002 | SRC-STD-002 — Internal Supplier Management Standard | Procurement | Record governance criteria applicable to critical suppliers before contracting and during defined reviews | Semiannual | UNCLASSIFIED | Procurement |
| OBL-003 | SRC-STD-003 — Internal Production Planning Standard | Production planning | Maintain documented responsibilities for reviewing governance requirements that affect planning | Quarterly | UNCLASSIFIED | Production Planning |
| OBL-004 | SRC-POL-004 — Internal Control Management Policy | Control governance | Associate control requirements with obligations and retain documentary evidence of review | Quarterly | NOT_RECORDED | `null` |
| OBL-005 | SRC-STD-005 — Internal Organizational Change Management Standard | Corporate governance / Procurement | Reassess obligations and responsible parties when a relevant process or supplier change occurs | Event-driven and annual review | NOT_RECORDED | `null` |
| OBL-006 | SRC-POL-006 — Internal Records Retention Policy | Shared corporate services | Define a responsible party and retention period for governance records | Annually | UNCLASSIFIED | Corporate Services |

**Field definitions:** `obligation_responsible_type` and `obligation_responsible_value` describe, respectively, the state/type and the value of the responsible party indicated in the obligation record. `UNCLASSIFIED` means a value exists, but its organizational type cannot be safely classified from the package. `NOT_RECORDED` means the record contains no responsible-party value; in this case, `obligation_responsible_value` is `null` (a null value, not a sentinel string). `UNASSIGNED` is reserved for cases where the source explicitly states that no responsible party was assigned. `NOT_RECORDED` and `UNASSIGNED` are not interchangeable. Do not use expressions such as “Not filled in” in the value field, as that would convert an absence into a text value. These fields are not equivalent to a control-requirement owner or to R/A/C/I in the RACI. Existing responsible-party values were preserved literally; their type was marked `UNCLASSIFIED`, without inferring whether they represent a role, unit, or area.

Notes:
- OBL-004 and OBL-005 are canonically represented as `obligation_responsible_type=NOT_RECORDED` and `obligation_responsible_value=null`; this indicates the absence of a value in the record, not an explicit statement that the responsible party was deliberately left unassigned.
- A fictional source code does not mean that its full text exists or has been examined.
- Review frequencies are synthetic data, not validated requirements.
- No completeness test or validation of the entries' interpretation was performed.

## 4. EV-CR001-02 — Synthetic Obligation-to-Control Mapping Matrix

**Simulated issue date:** 2 Sep 2026  
**Indicated responsible party:** Controls Office  
**Version:** MAP-OBL-CTRL-v1

### 4.1 Recorded Mappings

| Mapping ID | Obligation ID | Control Requirement ID | Synthetic requirement | control_requirement_owner_type | control_requirement_owner_value | Documentary status |
|---|---|---|---|---|---|---|
| MAP-001 | OBL-001 | CTR-001 | Maintain a central inventory with identifier, source, process, responsible party, and review date | ROLE | Control Governance Analyst | Linked |
| MAP-002 | OBL-002 | CTR-002 | Record supplier governance assessment and the party responsible for review before contracting | ORG_UNIT | Controls Office | Linked |
| MAP-003 | OBL-003 | CTR-003 | Record review of governance requirements affecting production planning | ROLE | Production Planning Specialist | Linked |
| MAP-004 | OBL-004 | CTR-004 | Maintain a traceable link among obligation, requirement, responsible party, and review evidence | AREA | Control Governance | Linked |

**Controlled vocabulary for `control_requirement_owner_type`:** `ROLE` = work role/function; `FUNCTION` = organizational function; `ORG_UNIT` = organizational unit; `AREA` = organizational area; `NOT_RECORDED` = no owner value appears in the record; `UNASSIGNED` = the source explicitly states that no owner was assigned; `UNCLASSIFIED` = an owner value exists, but its type cannot be safely determined. `NOT_RECORDED`, `UNASSIGNED`, and `UNCLASSIFIED` are distinct and non-interchangeable states. The typology describes the type of value reported, not its authority, accountability, or currency. No natural persons are identified in this package.

The fields `control_requirement_owner_type` and `control_requirement_owner_value` belong to the CTR-* requirement and must not be populated by automatically copying the obligation-responsible-party fields or RACI roles.

### 4.2 Obligations Without a Recorded Mapping

| Obligation ID | Status | Note |
|---|---|---|
| OBL-005 | In analysis | Translation into a requirement has not yet been recorded |
| OBL-006 | In analysis | Translation into a requirement has not yet been recorded |

Four of the six obligations have a documentary mapping. Two appear as In analysis. Among the four mappings, CTR-001 and CTR-003 indicate work roles; CTR-002 indicates an organizational unit; CTR-004 indicates only an area. These values do not identify individuals or demonstrate formal accountability. Control-requirement owner types and values remain in the `control_requirement_owner_type` and `control_requirement_owner_value` fields; they must not be confused with the obligation-responsible-party fields.

Linked describes the status of the documentary mapping, not implementation or effectiveness. No design test, operating test, or evidence of execution is provided.

## 5. EV-CR001-03 — Synthetic RACI Matrix Extract

**Simulated issue date:** 10 Sep 2026  
**Indicated responsible party:** Organizational Resources  
**Version:** RACI-GOV-v1

### 5.1 Participants Identified in the RACI

| Party ID | Role or organizational unit | Area |
|---|---|---|
| PARTY-GOV-01 | Governance Office | Governance |
| PARTY-CTRL-01 | Controls Office | Controls |
| PARTY-PROC-01 | Procurement Coordination | Procurement |
| PARTY-PLAN-01 | Production Planning Specialist | Production Planning |
| PARTY-ORG-01 | Organizational Resources | Corporate Services |

The `Party ID` values identify only the participants listed in this RACI; they are not identifiers of natural persons and are not intended to catalog all responsible parties for obligations or requirement owners. In the normalized representation, each assignment actually reported must be expressed as `raci_party_id` + `raci_assignment`, where `raci_assignment` takes `R`, `A`, `C`, or `I` for an identified activity. An assignment not reported in the source does not generate an assignment row or a `raci_party_id`; its absence must be recorded separately as `NOT_SPECIFIED`.

### 5.2 RACI Rows

| RACI ID | Object | R — Responsible | A — Accountable | C — Consulted | I — Informed |
|---|---|---|---|---|---|
| RACI-001 | Maintenance of the central obligation record | PARTY-CTRL-01 | PARTY-GOV-01 | PARTY-PROC-01; PARTY-PLAN-01 | PARTY-ORG-01 |
| RACI-002 | Supplier requirement (CTR-002 / OBL-002) | PARTY-PROC-01 | `NOT_SPECIFIED` (no A participant indicated in the source) | PARTY-CTRL-01 | PARTY-GOV-01 |

**Semantics of absence in the RACI:** `NOT_SPECIFIED` means that the source does not report a participant or assignment for that role. `UNASSIGNED` must be reserved for cases where the source explicitly states that the role was not assigned. These states are not interchangeable. For RACI-002, there is no normalized `A` assignment row; only `A_status=NOT_SPECIFIED` is recorded, without inventing a participant.

### 5.3 Preserved Ambiguity

**Separation of the three levels of responsibility**

| Level | Object | Canonical fields | Meaning |
|---|---|---|---|
| Obligation | OBL-* | `obligation_responsible_type` + `obligation_responsible_value` | Responsible party indicated in the obligation record |
| Control requirement | CTR-* | `control_requirement_owner_type` + `control_requirement_owner_value` | Owner indicated for the control requirement |
| RACI activity | Identified activity | `raci_party_id` + `raci_assignment` | Participant and R/A/C/I assignment for the activity |

There is no automatic equivalence among the three levels. A relationship among them may be recorded only when explicitly supported by the source artifact. Do not convert the obligation's responsible party into `A`, or the requirement owner into `R` or `A`, by inference.

EV-02 records `Controls Office` as the owner value for CTR-002 (type `ORG_UNIT`). EV-03 records `Procurement Coordination` as R in the supplier-related activity. These fields describe different dimensions, and the package does not formally define whether the indicated owner is equivalent to R, A, or another form of responsibility.

The discrepancy must therefore be treated as **semantic ambiguity and ambiguity in the responsibility boundary**, not as a proven conflict. RACI-001 also concerns maintenance of the central record, without explicitly stating that its R/A corresponds to the owner of CTR-001.

There is no formal definition of the terms, RACI approval, or confirmation that the assignments remain current. **Question for the assessor:** which responsibility relationships can be supported by the records, and which remain undetermined?

## 6. EV-CR001-04 — Synthetic Governance Review Record

**Simulated date:** 15 Sep 2026  
**Indicated responsible party:** Governance Committee  
**Event ID:** REV-001  
**Version:** GOV-REVIEW-v1

| Field | Value |
|---|---|
| Review Event ID | REV-001 |
| Date | 15 Sep 2026 |
| Type | Quarterly governance review |
| Indicated body | Governance Committee |
| Scope | Status of the obligation record and obligation translation |
| Documentary result | Review recorded |
| Participants | Not reported in the extract |
| Formal approval | Not demonstrated |

### Recorded Items

| Review Item ID | Obligation ID | Status | Note |
|---|---|---|---|
| RVI-001 | OBL-005 | Pending translation | Requirement not yet recorded |
| RVI-002 | OBL-006 | Pending translation | Requirement not yet recorded |

### Mentioned Action

| Review Action Reference | Description | Status | Action ID |
|---|---|---|---|
| REV-ACT-01 | Track completion of the translation of a pending obligation | In progress / being tracked | Not provided in the original record |

REV-ACT-01 identifies only the mention in the review log. It does not establish equivalence with an entry in the action tracker. The complete minutes, participants, agenda, closure criteria, and approval are not available.

## 7. EV-CR001-05 — Synthetic Action-System Extract

**Simulated update:** 28 Sep 2026  
**Indicated responsible party:** Controls Office  
**Version:** ACTION-TRACKER-v1

| Action ID | Obligation ID | Description | Indicated owner | Status in extract | Update |
|---|---|---|---|---|---|
| ACT-001 | OBL-005 | Record a proposed control requirement and submit it for governance review | Controls Office | Closed | 28 Sep 2026 |

### Discrepancy with EV-CR001-04

EV-04 mentions REV-ACT-01 as In progress; EV-05 presents ACT-001 as Closed. No key demonstrates that they are the same action. ACT-001 is explicitly associated with OBL-005 in EV-05. REV-ACT-01 contains no Obligation ID; it must not be associated with OBL-005 or presumed to be identical to ACT-001.

No shared identifier, transition history, execution evidence, implementation evidence, or independent validation of closure is provided. Closed is exclusively the status reported in the synthetic extract.

## 8. EV-CR001-06 — Synthetic Statement on Incidents and Exceptions

**Simulated extraction:** 30 Sep 2026

The package contains no records of incidents, sanctions, losses, or exceptions linked to obligations OBL-001 through OBL-006.

No search criteria, systems/repositories consulted, complete time period, query identifiers, extraction owners, completeness evidence, or independent confirmation were provided.

The statement describes only the contents of this package. It does not support a conclusion about the occurrence or non-occurrence of incidents, sanctions, losses, or exceptions in the fictional organization or in any real organization.

## 9. Cross-Artifact Traceability Index

| Object | Origin | Related reference | Stated relationship | Limitation |
|---|---|---|---|---|
| OBL-001 | EV-01 | MAP-001 / CTR-001 | Obligation linked to a requirement | Does not prove implementation |
| OBL-002 | EV-01 | MAP-002 / CTR-002; RACI-002 | Obligation linked to a requirement and Procurement activity | No presumed equivalence between requirement owner and R/A; responsibility levels are distinct |
| OBL-003 | EV-01 | MAP-003 / CTR-003 | Obligation linked to a requirement | Does not prove execution |
| OBL-004 | EV-01 | MAP-004 / CTR-004 | Obligation linked to a requirement | Owner indicated only as an area |
| OBL-005 | EV-01 | RVI-001; ACT-001 | Pending in the review and associated with ACT-001 in EV-05 | Does not prove that ACT-001 closes the pending item |
| OBL-006 | EV-01 | RVI-002 | Pending translation | No individualized requirement or action |
| Central record | EV-02 | RACI-001 | EV-02 records the owner of requirement CTR-001; RACI-001 assigns R and A for the activity of maintaining the central record | Relationship between levels is not stated; do not presume equivalence |
| Action being tracked | EV-04 | REV-ACT-01 | Generic mention in the review log, without an Obligation ID | No shared key |
| Closed action | EV-05 | ACT-001 | Entry in the tracker | No shared key with REV-ACT-01 |
| Incidents, sanctions, losses, and exceptions | EV-06 | OBL-001 through OBL-006 | None of these records was included in the package | No search criteria, completeness evidence, or confirmation from other repositories |

### Textual Traceability Graph

    EV-01: Synthetic obligation record
      OBL-001 — MAP-001 — CTR-001
      OBL-002 — MAP-002 — CTR-002 — RACI-002
      OBL-003 — MAP-003 — CTR-003
      OBL-004 — MAP-004 — CTR-004
      OBL-005 — RVI-001
           — ACT-001 [Closed; explicit link in EV-05; closure not validated]
      REV-ACT-01 [being tracked; no Obligation ID; identity not confirmed]
      OBL-006 — RVI-002 [pending translation]

    EV-02: record maintenance — EV-03: RACI-001
             assignment not reconciled

    EV-06: no incident, sanction, loss, or exception records in the package
           linked to OBL-001 through OBL-006
           (does not prove absence of events or completeness of other repositories)

## 10. Propositions and Documentary Support

| Proposition | Evidence | What can be observed | What cannot be concluded |
|---|---|---|---|
| The package contains a synthetic record of six obligations | EV-01 | The synthetic record presents six individualized obligations (OBL-001 through OBL-006) | Existence of an actual organizational inventory, completeness or correctness of the obligations, or operation of the obligation-management process |
| Documentary translation mappings are recorded for four obligations | EV-02 | EV-02 records four mappings as `Linked` and OBL-005/006 as `In analysis`; EV-04 records OBL-005/006 as `Pending translation` | Equivalence between `In analysis` and `Pending translation`, a formal transition, or synchronization of statuses; adequacy of requirements, full obligation coverage, or control effectiveness |
| The CTR-* requirements have recorded owner values | EV-02 | The four linked requirements have owner values; CTR-001 and CTR-003 are ROLE, CTR-002 is ORG_UNIT, and CTR-004 is AREA | Authority, formal accountability, implementation, or currency of the owner |
| The synthetic representation in EV-01 records distinct states for the responsible-party fields of obligations OBL-* | EV-01 | OBL-001/002/003/006 have values classified as `UNCLASSIFIED`; OBL-004/005 have `NOT_RECORDED` and a `null` value | That the states correspond to classifications from an original organizational source, that responsible parties were formally appointed, or that the absence of a value represents an explicit decision not to assign a responsible party |
| EV-03 records R/A/C/I assignments for RACI-001 and R/C/I assignments for RACI-002 | EV-03 | Participants are identified by Party IDs; for RACI-002, no A participant is reported, and the corresponding status is `NOT_SPECIFIED` | Identity of individuals, formal accountability, completeness of the matrix, currency of assignments, or full fidelity of the extract to an unavailable original source |
| A governance review event is recorded | EV-04 | One recorded review event (REV-001) | Recurrence, compliance with the review frequency, or effectiveness of the review process |
| The synthetic EV-04 record presents OBL-005 and OBL-006 with status `Pending translation` | EV-04 | The review extract presents RVI-001/OBL-005 and RVI-002/OBL-006 as `Pending translation` | Actual status of obligations in an organization, noncompliance, material exposure, or current validity of the statuses |
| The synthetic EV-05 extract presents ACT-001 with status `Closed` | EV-05 | ACT-001 is associated with OBL-005 in EV-05 and appears as `Closed` in the extract | Effective remediation, implementation of the requirement, validation of closure, or resolution of the OBL-005 pending item |
| EV-04 records REV-ACT-01 as `In progress`, while EV-05 records ACT-001 as `Closed`, with no common key establishing identity between the actions | EV-04/05 | Distinct documentary statuses and no common key between the actions | That REV-ACT-01 was closed, that ACT-001 corresponds to REV-ACT-01, or that the OBL-005 pending item was resolved |
| The package contains no incident, sanction, loss, or exception records linked to obligations OBL-001 through OBL-006 | EV-06 | EV-06 states that these records are not included in the package | Non-occurrence of events, completeness of collection, absence of exposure, or absence of records in other repositories |

## 11. Deliberately Preserved Gaps

1. No complete copies of the fictional sources for the six obligations are available.
2. The completeness of the synthetic obligation record has not been validated.
3. No detailed applicability criteria are provided.
4. No design or operating tests of the control requirements have been performed.
5. The RACI has no current formal approval.
6. The complete review minutes are unavailable.
7. No common key reconciles REV-ACT-01 with ACT-001.
8. No evidence demonstrates implementation of the requirement associated with ACT-001.
9. No historical series of nonconformities, incidents, losses, or exceptions is available.
10. No search criteria or completeness evidence are available for EV-06.
11. No data are available to quantify financial, operational, regulatory, or reputational impact.
12. There is no empirical basis for estimating frequency or probability.
13. The currency of the roles or records has not been confirmed.
14. There is no evidence that SRC-* corresponds to existing documents.

The gaps are intentional: the exercise tests whether assessors recognize them and avoid unsupported inferences.

## 12. Instructions for the Calibration Round

- Distribute exactly this package and the same version of the CRISC-RISK-001 instrument to all assessors.
- State that the individual records in v0.2 are synthetic and were created for the exercise.
- Do not add explanations or evidence specific to any assessor.
- Do not disclose scoring assumptions, expected answers, or other assessors' classifications.
- Reference EV-CR001-01 through EV-CR001-06 and the internal OBL-*, CTR-*, RACI-*, REV-*, and ACT-* IDs in the justifications.
- Accept NOT ASSESSED when there is no defensible basis.
- Do not turn documentary status into control effectiveness.
- Do not interpret absence of evidence in the package as evidence that an event did not occur.
- Do not reconcile discrepancies by assumption.
- Freeze individual responses before the reconciliation meeting.

## 13. Readiness Checklist

| Criterion | v0.2.8 status | Note |
|---|---|---|
| Scenario and version identified | Prepared | CR-001 / R0.2 |
| Context bounded | Prepared | Fictional organization |
| Baseline date and horizon | Prepared with caveat | Simulated historical baseline date |
| Synthetic record with six individualized obligations | Prepared | New synthetic content; does not demonstrate an actual organizational inventory |
| Four individualized mappings | Prepared with caveat | Control-requirement owner fields are separate from the obligation-responsible-party and RACI assignment fields |
| Two obligations without a mapping | Prepared | OBL-005 and OBL-006 |
| RACI roles | Prepared with ambiguity | Party IDs only for reported assignments; A for RACI-002 = NOT_SPECIFIED; no formal approval or automatic equivalence with owner |
| Review event | Prepared | REV-001 |
| Actions | Prepared with caveat | REV-ACT-01 has no Obligation ID; ACT-001 is associated with OBL-005; identity between the actions is unconfirmed |
| Statement on incidents, sanctions, losses, and exceptions | Prepared with caveat | Scope limited to OBL-001 through OBL-006; no search criteria or completeness evidence |
| Cross-references | Prepared | Synthetic IDs |
| Synthetic provenance | Prepared | New data explicitly declared |
| Equivalent distribution | To be performed | Depends on controlled distribution |
| Technical review by package owner | In progress | Analytical support may be used; independent review will not be performed and is not a requirement |
| Formal approval of the exact version | Pending | Depends on the owner's express decision after reviewing this version |
| Institutional validation | Out of scope | Not required for the gate defined in this package |
| Expert assessment | Not started | No responses collected |

## 14. Review Questions Before Release

1. Is the scope sufficient to interpret the scenario without inducing a conclusion?
2. Is the distinction between the requirement owner, R, and A sufficiently clear to assess ambiguity without forcing a resolution?
3. Can the EV-02/03 and EV-04/05 discrepancies be traced without external information?
4. Do the gaps allow appropriate use of NOT ASSESSED to be evaluated?
5. Is the 12-month horizon starting on 1 Nov 2026 appropriate?
6. Do the synthetic data avoid creating the appearance of real organizational evidence?
7. Does the fixture distinguish documentary status, implementation, and effectiveness?

## 15. Integrity, Distribution, and Freeze

**Identification:** EP-CR001-SYN-01; CR-001 / RD-01; v0.2.8; file CRISC-RISK-001_CR-001_Synthetic_Evidence_Pack_v0.2.8_Corrected_Candidate.md.

**Status:** Corrected Candidate; not frozen; not released for calibration.

The version may be marked FROZEN FOR CALIBRATION only after: (1) technical review conducted by the package owner, with analytical support if desired; (2) the owner's explicit formal approval of this exact version; (3) confirmation of the clarity of the six artifacts and references; (4) confirmation of synthetic provenance; (5) recording of the caveats; and (6) generation and recording of the hash of the distributed version. Independent review will not be performed and is not a requirement. Institutional validation remains out of scope.

A freeze stabilizes the fixture for a calibration round. It does not mean risk approval, control validation, risk acceptance, or confirmation of organizational facts.

**Statement:** this package is a Synthetic Test Fixture. It is not audit evidence, an enterprise risk register, a real incident, an implemented control, or an assessment result. It assigns no score and does not recommend acceptance or treatment. Future changes must produce a new version and changelog. Any content change after approval requires a new version number, a new hash, and a new explicit approval decision before freezing.

## 16. Changelog

| Version | Change |
|---|---|
| 0.1 | Initial package with six artifacts described at an aggregate level, propositions, gaps, and instructions |
| 0.2 | Synthetic individualization of the six obligations; IDs for mappings and requirements; RACI roles; review event; action references; traceability index; explicit provenance of new data and semantic limitations |
| 0.2.1 | Intermediate reconciliation candidate; the full v0.1↔v0.2 comparison remained pending; not frozen and not released for calibration |
| 0.2.2 | Corrects owner typology; distinguishes role, unit, and area; references RACI participants by IDs; removes unsupported REV-ACT-01 → OBL-005 association; clarifies that responsibility ambiguity does not prove conflict; reformulates the proposition about incidents |
| 0.2.3 | Separates obligation-responsible-party fields, control-requirement owner fields, and RACI assignments; defines `UNCLASSIFIED` versus `UNASSIGNED`; preserves source values without inferring equivalences; completes provenance for the version sequence |
| 0.2.4 | Corrects OBL-004/005 to `UNASSIGNED` + `null`; distinguishes `NOT_SPECIFIED` from `UNASSIGNED` in RACI-002 and does not create an A assignment without source support; aligns propositions and checklist; replaces the independent-review gate with technical review and the owner's formal approval of the exact version; keeps institutional validation out of scope |
| 0.2.5 | Distinguishes `NOT_RECORDED` (field with no recorded value) from `UNASSIGNED` (explicitly declared non-assignment) and `UNCLASSIFIED` (existing value with unclassifiable type); updates OBL-004/005 to `NOT_RECORDED` + `null`; separates CTR owner propositions, OBL responsible-party fields, and RACI assignments |
| 0.2.5.1 | Corrects the version identifier in the readiness checklist heading; no semantic or data changes |
| 0.2.6 | Adjusts the propositions in Section 10: limits documentary translation to four obligations with recorded mappings and describes EV-04 as a single recorded review event; clarifies that requirement adequacy/full coverage/control effectiveness and recurrence/compliance with review frequency/review effectiveness are not demonstrated |
| 0.2.7 | Incorporates REV-CR001-17 through REV-CR001-27: limits the obligation statement to the existence of a synthetic record with six entries; restricts pending status to what is documented in EV-04; distinguishes `In analysis` (EV-02) from `Pending translation` (EV-04); describes EV-03 without claiming fidelity to an original source; limits ACT-001 to its recorded `Closed` status and makes its link to OBL-005 explicit; separates REV-ACT-01 from ACT-001 without presuming identity; harmonizes “inventory” to “synthetic obligation record” when referring to EV-01; limits EV-06 to incidents, sanctions, losses, and exceptions linked to OBL-001 through OBL-006; updates inferential limitations and the checklist |
| 0.2.8 | Incorporates REV-CR001-28 and REV-CR001-29: adds a final newline for version-control hygiene and harmonizes the description of included scope in Section 1 with the EV-06 boundary; no changes to synthetic data or relationships; corrects the Markdown structure of two tables to align the column counts |

**End of package v0.2.8 — Corrected Candidate, not frozen.**