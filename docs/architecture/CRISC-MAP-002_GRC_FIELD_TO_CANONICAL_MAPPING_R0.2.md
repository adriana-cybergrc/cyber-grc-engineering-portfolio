# CRISC-MAP-002 — GRC Automation Lab Field-to-Canonical Semantic Mapping

**Version:** R0.2  
**Status:** Proposed — Review Required  
**Parent:** CRISC-MAP-001 R0.2  
**Baseline branch:** `main`  
**Baseline commit:** `9a85d5ee591d5bf05019774e082538dcb4039dc8`  
**Review date:** 2026-11-30  
**Supersedes for current source mapping:** R0.1 (historical baseline retained)  
**Related:** CRISC-DATA-001 R0.1, CRISC-ARCH-001 R0.1, CRISC-MAP-001 R0.2

## 1. Purpose and review boundary

This revision updates the GRC Automation Lab field-to-canonical mapping using the current tracked source files, CSV fixtures and logical data model.

Review method: remote GitHub source inspection at the stated `main` baseline. No code was executed. No tests, migrations, database profiling, data reconciliation or runtime inspection were performed. No source, fixture, schema, database or configuration was changed.

The review establishes code-level behavior and structural constraints, not the contents of any runtime database or the occurrence of real-world duplicate/collision cases. R0.1 remains preserved as a historical mapping at its earlier baseline.

## 2. Source inventory and consumers

| Source | Current role | Observed consumer/use |
|---|---|---|
| `data/controls.csv` | Control definitions and expected evidence descriptions | `grc_automation.py` evaluator |
| `data/evidence.csv` | Evidence submission and expiry metadata | Evaluator and operational metrics |
| `data/tasks.csv` | Task status and due-date input | Evaluator and operational metrics |
| `data/risk_register.csv` | Starter risk register | `src/risk_register.py` validation/reporting |
| `src/audit_store.py` | Audit run, finding entity/occurrence and finding-linked remediation lifecycle | Called by `grc_automation.py` when persisting audit runs |
| `src/remediation_store.py` | Separate remediation current-state register and append history | Imported by `grc_analytics.py` |
| `src/grc_analytics.py` | Historical audit analytics and operational metrics | Reads `remediation_records/history`, not `remediation_cases/events` |
| `src/grc_dashboard.py` | HTML reporting from generated analytics/register outputs | Displays the legacy remediation register/history outputs |
| `src/run_grc_pipeline.py` | Sequential evaluator, analytics and dashboard orchestration | Invokes the three scripts in order |

This source path distinction is material: the finding-linked lifecycle and the separate remediation register are both present in the repository, but the inspected analytics consumer reads the separate register/history implementation. The existence of both schemas does not establish a unified lifecycle or a single dashboard view over both.

## 3. CSV field mapping

### 3.1 Controls — `projects/grc-automation-lab/data/controls.csv`

| Field | Canonical candidate | Semantic mapping and constraint |
|---|---|---|
| `control_id` | Control.source_external_id | Source-scoped key; no enterprise-wide identity |
| `control_name` | Control.name | Descriptive label; not a unique key |
| `framework` | Requirement/Control framework reference | Framework label only; no requirement identifier, version or applicability |
| `owner` | Control.owner_reference | Free-text value; no Organization/BusinessUnit/person reference |
| `required_evidence` | Control.expected_evidence_description | Expected evidence description, not submitted evidence |
| `active` | Control.lifecycle_status | Boolean-like source value; preserve raw value and parsing rule |

The current evaluator uses active controls and their IDs to generate findings. The CSV does not represent a versioned control definition, scope, control objective, test procedure or dated ControlAssessment.

### 3.2 Evidence — `projects/grc-automation-lab/data/evidence.csv`

| Field | Canonical candidate | Semantic mapping and constraint |
|---|---|---|
| `evidence_id` | EvidenceRecord.source_external_id | Source-scoped identifier |
| `control_id` | EvidenceRecord-to-Control relation | Resolve in source namespace; not a global FK |
| `evidence_name` | EvidenceRecord.name | Metadata label |
| `status` | EvidenceRecord.submission_status | Raw vocabulary includes Submitted/Pending; normalization must be versioned |
| `submission_date` | EvidenceRecord.submitted_at | Date precision; blank is unknown/not submitted, not a timestamp |
| `expiry_date` | EvidenceRecord.valid_until | Date precision; blank means no expiry recorded, not necessarily no expiry |

**Evidence boundary:** these rows do not contain an artifact URI, digest, storage locator, media type, classification, collector/verifier identity, retention policy or chain-of-custody record. They represent evidence metadata, not the artifact bytes or proof of artifact integrity.

The evaluator can generate findings from a missing evidence row, a non-Submitted status, a missing expiry date or an expired date. Those are distinct conditions and should not be collapsed into one generic evidence status.

### 3.3 Tasks — `projects/grc-automation-lab/data/tasks.csv`

| Field | Canonical candidate | Semantic mapping and constraint |
|---|---|---|
| `task_id` | RemediationTask.source_external_id | Source-scoped task identifier |
| `control_id` | Task-to-Control relation | Control association only; no finding key |
| `task_name` | RemediationTask.description | Free text |
| `owner` | RemediationTask.owner_reference | Free text |
| `due_date` | RemediationTask.due_at | Date precision |
| `status` | RemediationTask.status | Task vocabulary, distinct from finding and case lifecycle |

The evaluator independently generates `SLA_OVERDUE` findings for overdue, non-completed tasks. The task row is not persisted as either `remediation_cases` or `remediation_records` by this evaluator path. The source task does not identify a particular finding, and the remediation register key does not include `task_id`.

### 3.4 Risk register — `data/risk_register.csv`

| Field | Canonical candidate | Semantic mapping and constraint |
|---|---|---|
| `risk_id` | Risk.source_external_id | Source-scoped ID |
| `scenario` | Risk.scenario | Preserve source text |
| `asset` | Risk-to-Asset candidate relation | Free-text asset label; not a resolved Asset ID |
| `probability` | RiskAssessment.likelihood_raw | Ordinal 1–5; retain scale and method version |
| `impact` | RiskAssessment.impact_raw | Ordinal 1–5; retain scale and method version |
| `owner` | Risk.owner_reference | Free text |
| `status` | RiskAssessment.status (candidate) | Vocabulary and lifecycle semantics require approval |
| `treatment` | RiskTreatment.strategy (candidate) | No treatment plan, approval or effectiveness evidence in the row |

The implementation validates required fields, duplicate risk IDs and 1–5 integer values. It computes probability × impact and maps the result to illustrative bands. The source itself identifies this as an educational starter, not a calibrated enterprise risk model.

It does not represent inherent and residual risk separately, risk appetite, confidence, uncertainty, methodology version, treatment effectiveness, accountable acceptance or a formal risk decision. Do not map the score directly to an enterprise risk rating without an approved methodology.

## 4. Audit and finding identity model

### 4.1 Audit execution and raw findings

The audit schema contains:

- `audit_runs`: run ID, execution timestamp, controls evaluated and finding count.
- `audit_findings`: finding ID, run ID, control ID, finding type, severity and details.
- `finding_entities`: persistent finding identity, source identity, severity and first/last-seen timestamps.
- `finding_occurrences`: links a persistent entity to a specific audit finding and run, with a details snapshot and observed timestamp.

Canonical mapping:

| Source table | Canonical candidate | Semantics |
|---|---|---|
| `audit_runs` | AssessmentRun / AuditExecution | One execution record; local integer ID |
| `audit_findings` | FindingOccurrence (source record) | Run-scoped finding output |
| `finding_entities` | Finding | Persistent entity across repeated observations |
| `finding_occurrences` | FindingOccurrence | Link between persistent finding, audit finding and run |

The evaluator currently emits structured source identity components:

`control_id`, `finding_type`, `source_type`, `source_record_id`.

For the current evaluator, source types include `CONTROL_REQUIREMENT`, `EVIDENCE` and `TASK`. The source record ID is the control, evidence or task identifier, respectively. These values must remain source-scoped; identical text IDs in different source namespaces are not automatically the same entity.

### 4.2 Finding key construction

The current implementation normalizes the four identity components by converting to strings, trimming surrounding whitespace, rejecting null/empty values and preserving case. It then joins the components with a literal pipe character and hashes the result with SHA-256.

The database also stores the four identity components and checks that the stored tuple matches the incoming tuple when an existing key is reused.

**Material limitation:** the delimiter is not escaped or prohibited in the identity components. Distinct tuples can therefore serialize to the same pre-hash string if a component contains `|`. The stored-tuple check detects a mismatch when the resulting key already exists and raises an error; the reviewed path does not silently accept that mismatch. Nevertheless, the serialization is ambiguous and can reject otherwise distinct source identities. This is a deterministic serialization ambiguity, not a SHA-256 cryptographic collision.

Do not change the current hash format in place: existing persisted keys may depend on it. Any future identity version requires a compatibility design, explicit versioning, dual-key/crosswalk strategy and regression evidence.

### 4.3 Temporal semantics

The entity upsert records first-seen time on initial insertion and updates severity and last-seen time on conflict. The occurrence table stores the observation timestamp and details snapshot. The inspected upsert updates `last_seen_at` directly to the incoming observation time; no monotonic maximum rule is visible in this function. A backdated observation can therefore move the stored last-seen timestamp backwards.

This is a code-level risk requiring a separately authorized synthetic test and a policy decision. Do not assume monotonic temporal behavior from the field names.

## 5. Two remediation models — semantic comparison

### 5.1 Model A: finding-linked lifecycle — `remediation_cases` / `remediation_events`

| Attribute | Observed contract |
|---|---|
| Case identity | `case_id` primary key; currently initialized from `finding_key` |
| Finding relation | `finding_key` unique and FK to `finding_entities` |
| Cardinality | At most one case per persistent `finding_key` |
| State | `OPEN`, `IN_REMEDIATION`, `PENDING_VALIDATION`, `RESOLVED`, `REOPENED` |
| Verification | `PENDING`, `PASS`, `FAIL` |
| Current fields | Owner, corrective action, evidence reference, validation timestamp, verification result, created/updated timestamps |
| Event history | `remediation_events` with event type, actor, reason, before/after snapshots, occurrence time and optional source history ID |
| Automatic behavior | A new finding creates an OPEN case and SYSTEM event; recurrence after RESOLVED changes it to REOPENED, resets validation result/timestamp and records a SYSTEM event |

This model is finding-granular. It preserves the distinction between a persistent finding and its occurrences. The case's `finding_key` relation is structurally stronger than a control/type pair.

**Lineage limitation:** `source_history_id` is nullable and UNIQUE, but in the current schema it has no foreign key to `remediation_history`. It can carry a source reference, but referential integrity to the separate history table is not enforced by SQLite. The field must not be treated as a guaranteed cross-model link.

### 5.2 Model B: separate remediation register — `remediation_records` / `remediation_history`

| Attribute | Observed contract |
|---|---|
| Current-state identity | Composite primary key `(control_id, finding_type)` |
| Finding relation | No FK or `finding_key`; no source type or source record ID |
| Current state | Owner, corrective action, evidence reference, validation timestamp, verification result, updated timestamp and actor/reason metadata |
| History | Append-only inserts in `remediation_history` with event type and before/after snapshots |
| Write behavior | Upsert current state by composite key and append a history row in the same transaction |
| Consumers | `grc_analytics.py` loads these tables; dashboard outputs use this register/history path |

The write function requires control ID, finding type, owner and corrective action. A PASS requires evidence reference and timezone-aware ISO 8601 `validated_at`. For non-PASS outcomes, the validation timestamp is cleared. The derived status distinguishes VALIDATED, PENDING_VALIDATION, REJECTED and IN_REMEDIATION.

Actor, validator and change-reason metadata remain optional for backward compatibility. Their presence is therefore not guaranteed for every history record.

**Material identity limitation:** the composite key does not distinguish two findings under the same control and finding type when their source types or source record IDs differ. The upsert updates the same current-state row for that pair. This creates a structural aggregation/overwrite risk if multiple distinct finding entities share the pair. The repository inspection does not establish that such a collision has occurred in any runtime database.

### 5.3 Why the models are not interchangeable

| Dimension | Model A: cases/events | Model B: records/history |
|---|---|---|
| Identity granularity | Persistent `finding_key` | `control_id + finding_type` |
| Source identity | Indirectly through finding entity | Not represented |
| Cardinality | One case per finding key | One current row per control/type pair |
| Recurrence | Explicitly reopens a resolved case | Event classification based on prior/new verification result |
| Current status | Explicit case status plus verification result | Derived status from verification/evidence/timestamp |
| Event lineage | Case event snapshots; optional source history ID without FK | History snapshots and optional actor/reason |
| Consumer observed | Persisted by audit lifecycle path | Read by analytics and dashboard pipeline |

A direct row-to-row copy would not preserve identity semantics, state semantics or event history. A control/type crosswalk could map multiple Model A cases to one Model B record. Conversely, Model B does not contain enough source identity to determine which specific finding-linked case it represents.

**Decision:** preserve both models as separate source systems until a documented, read-only reconciliation proves the cardinality, lineage and conflict behavior. Do not merge, rename, drop, synchronize or redirect either write path under this mapping.

## 6. Evidence semantics and assurance boundary

Three distinct concepts must remain separate:

1. **Expected evidence** — the control's description of what should be supplied.
2. **Evidence record/metadata** — the CSV submission/status/date row or remediation evidence reference.
3. **Evidence artifact** — the actual controlled file/object, with integrity, provenance, access, retention and custody attributes.

The current CSV and remediation fields support the first two only. A non-empty `evidence_reference` does not prove that the artifact exists, is accessible, is authentic, is unaltered, is in scope or was independently reviewed.

The legacy remediation store's VALIDATED status is derived from PASS plus non-empty evidence reference plus timezone-aware validation timestamp. This is a local status rule; it is not proof of independent verification or artifact custody.

Canonical target design should separate `EvidenceRecord` from `EvidenceArtifactReference` and preserve source metadata, artifact locator, digest algorithm/value, media type, classification, collection/verification actor, timestamps, retention and custody events where those are actually available.

## 7. Risk, control and SoD semantic boundaries

- `Control` is a definition; the current control CSV does not fully model version, applicability or scope.
- `ControlAssessment` is a dated evaluation; the evaluator produces findings but the reviewed CSV does not provide a full assessment entity with methodology/version and assessor.
- `Requirement` is not equivalent to the framework label in the control row.
- `Risk` is a scenario; probability/impact fields are ordinal inputs, not calibrated risk values.
- `RiskAssessment` is a dated evaluation; inherent/residual state, uncertainty and methodology version are not represented.
- SoD analyzer matches are rule-based candidate conflicts with `REQUIRES_REVIEW`; they are not a finding of fraud, proof of misuse or approved mitigation.
- Task status, finding status, case status and verification result are different state machines and must not be normalized into a single generic status without explicit mapping rules.

## 8. Canonical crosswalk — current and target state

| Canonical concept | Current source | Mapping status | Outstanding semantic work |
|---|---|---|---|
| Control | controls.csv | Partial | Stable ID, version, scope, owner reference, applicability |
| EvidenceRecord | evidence.csv | Partial | Source identity, status vocabulary, date semantics |
| EvidenceArtifactReference | None | Not implemented | Artifact URI, digest, storage, classification, retention, custody |
| RemediationTask | tasks.csv | Partial | Link to finding/case, task lifecycle and owner identity |
| AssessmentRun | audit_runs | Partial | Scope, evaluator/version, input snapshot and reproducibility |
| Finding | finding_entities | Partial | Versioned identity serialization and source namespace |
| FindingOccurrence | audit_findings + finding_occurrences | Partial | Observation/event time and immutable source snapshot |
| RemediationCase | remediation_cases | Implemented prototype | Ownership, decision semantics and explicit validation authority |
| RemediationEvent | remediation_events | Implemented prototype | Enforced cross-model lineage and actor provenance |
| Remediation register | remediation_records | Implemented prototype | More granular identity or documented aggregation semantics |
| Remediation history | remediation_history | Implemented prototype | Mandatory/optional metadata policy and event semantics |
| Risk | risk_register.csv | Starter | Resolved asset relation and stable identity |
| RiskAssessment | risk_register.csv + scoring code | Illustrative | Methodology, inherent/residual, confidence, appetite and approval |
| SoD conflict candidate | SoD rules + assignments | Implemented prototype | Rule version/provenance, effective dates, mitigation review and identity source |

"Implemented prototype" here means source implementation is present; it is not a claim of runtime deployment, current test success or operational effectiveness.

## 9. Read-only reconciliation plan and decision gates

The next technical increment should remain read-only until its own approval. It should produce:

1. **Schema inventory:** actual sanitized database table definitions, indexes, foreign keys, migration versions and row counts.
2. **Access-path inventory:** every code path that creates, reads, updates or exports each remediation table.
3. **Identity crosswalk:** preserve Model A `finding_key` and all four identity components; preserve Model B composite key; explicitly identify one-to-many/many-to-one/ambiguous matches.
4. **Conflict/orphan report:** unmatched cases, records, history rows, events, duplicate candidate pairs and missing source references.
5. **State mapping proposal:** map case status, verification result and legacy derived status independently; do not infer equivalence from similar labels.
6. **Event lineage proposal:** retain source table, source primary key, source event type, actor/reason, before/after snapshots and source timestamps.
7. **Evidence-reference assessment:** classify reference-only values separately from verified artifact references.
8. **Temporal assessment:** compare event time, validation time, update time, ingestion time and observation time; identify timezone and monotonicity assumptions.
9. **Synthetic acceptance design:** include multiple findings sharing one control/type pair, repeated occurrences, resolved-then-reopened cases, missing/ambiguous lineage, and evidence reference without artifact.
10. **Compatibility gate:** only after explicit approval, design idempotency, rollback, backup/restore, dual-read reconciliation and consumer compatibility.

No row-level reconciliation can be claimed until a sanitized representative database or reproducible synthetic database is supplied and inspected. The repository source alone cannot establish the actual runtime cardinalities or historical data quality.

## 10. Findings and decisions

| ID | Finding | Impact | Current disposition |
|---|---|---|---|
| MAP2-01 | Two remediation models coexist with different identities and consumers | Direct consolidation risks losing identity/state/history semantics | Preserve both; read-only reconciliation required |
| MAP2-02 | Model B key omits source type and source record ID | Distinct findings may share/overwrite one current-state row | Structural risk; runtime occurrence unverified |
| MAP2-03 | Model A is linked to persistent finding identity | More granular finding-level case mapping | Retain current identity contract pending versioned design |
| MAP2-04 | Model A source_history_id has no FK to legacy history | Cross-model lineage is not referentially guaranteed | Treat as optional reference only |
| MAP2-05 | Finding key serialization uses unescaped pipe delimiter | Distinct identity tuples can serialize ambiguously; stored tuple check rejects mismatch | Do not change hash in place; versioned compatibility design |
| MAP2-06 | last_seen_at is updated to incoming observed_at | Backdated observation may move last-seen time backwards | Temporal policy and synthetic test required |
| MAP2-07 | Evidence rows/references do not establish artifact custody/integrity | VALIDATED label can overstate evidence assurance if interpreted broadly | Keep metadata and artifact assurance separate |
| MAP2-08 | Task, finding, case and verification statuses are distinct | Naive status normalization can corrupt lifecycle semantics | Maintain separate state vocabularies |
| MAP2-09 | Risk scoring is ordinal and illustrative | Not suitable as a calibrated enterprise risk decision | Keep starter designation and method caveat |
| MAP2-10 | Runtime data and test execution were not inspected | Actual cardinalities, orphan rates and test status unknown | No runtime or test claim |

## 11. Change control and acceptance

- R0.1 remains unchanged as historical record; this is an additive revision.
- This document is a static source-semantic review, not a runtime database audit.
- No test was executed and no test status is changed by this document.
- No schema, migration, code, CSV, dashboard, database or runtime environment was modified.
- No table consolidation, data migration, write-path change, PR or merge is authorized by this document.
- Any implementation requires a separate reviewed plan and explicit approval.

## 12. Change log

- **R0.2 (2026-11-30):** updates source mapping to `main@9a85d5e`; records actual consumers and distinct remediation identity semantics; documents Model B aggregation risk, Model A optional non-FK lineage, finding-key delimiter ambiguity, last-seen temporal limitation, evidence assurance boundaries and read-only reconciliation gates. No runtime database was inspected and no tests were executed.
