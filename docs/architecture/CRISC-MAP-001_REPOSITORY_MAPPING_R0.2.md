# CRISC-MAP-001 — Repository-to-Target Data Model Mapping

**Version:** R0.2  
**Status:** Proposed — Review Required  
**Baseline branch:** `main`  
**Baseline commit:** `9a85d5ee591d5bf05019774e082538dcb4039dc8`  
**Review date:** 2026-11-30  
**Supersedes for current-state mapping:** R0.1 (historical baseline retained)  
**Related:** CRISC-STATUS-001 R0.2, CRISC-ARCH-001 R0.1, CRISC-DATA-001 R0.1, CRISC-MAP-002 R0.1, CRISC-VM-001 R0.1

## 1. Purpose and review boundary

This revision reconciles the repository inventory and maturity statements against the current `main` tree. It is a documentation-only, remote, read-only review.

It does not inspect the user's local working tree or runtime databases; execute tests; run migrations; validate GitHub Pages behavior; inspect untracked files; or establish production deployment, operational effectiveness, certification, or complete compliance.

R0.1 remains preserved as a historical snapshot. Its baseline was `51234930d5305bb88835235d7ad3bf5610b0eedb`. Its 66-path count and statements about which CRISC documents were present refer to that earlier observation, not this baseline.

## 2. Current repository inventory

The recursive Git tree for `main` at the baseline commit returned **52 tracked file blobs** and was not truncated.

| File class | Count | Interpretation |
|---|---:|---|
| Markdown | 17 | Portfolio, project, roadmap, standards and architecture documentation |
| Python | 22 | 12 source/support files and 10 test files |
| CSV | 8 | Synthetic/sample inputs and outputs |
| HTML | 2 | Executive dashboard prototypes |
| Workflow YAML | 1 | GitHub Actions quality workflow |
| Other tracked files | 2 | `.gitignore` and `LICENSE` |
| **Total** | **52** | Tracked file blobs in the inspected tree |

The repository includes these principal areas:

- Root: portfolio README, license, ignore rules, starter risk register data.
- `docs/`: architecture, portfolio standards, master roadmap and CRISC architecture/data/mapping/vulnerability-management artifacts.
- `projects/grc-automation-lab/`: Python implementation, SQLite persistence modules, tests, CSV fixtures and HTML dashboards.
- `projects/sap-grc-sod-lab/`: synthetic SoD data, analyzer, sample findings and tests.
- `projects/cyber-grc-risk-register/`: project README; implementation and data are at repository-level `src/` and `data/`.
- `projects/ai-cyber-risk-governance/` and `projects/sap-security-lab/`: scope/charter READMEs only.
- `projects/cybersecurity-research/`: research coordination catalog; detailed research repositories are separate.
- `tools/` and root `tests/`: read-only SQLite profiler and its tests, plus risk-register tests.

The current tree contains the CRISC architecture, data model, MAP-001 R0.1, MAP-002 R0.1 and VM-001 R0.1 documents. This corrects the historical R0.1 statement that CRISC artifacts were absent from the inspected `main` tree.

## 3. Component maturity and target mapping

| Component | Current repository evidence | Observed capability | CRISC target mapping | Maturity and limits |
|---|---|---|---|---|
| GRC Automation Lab | `projects/grc-automation-lab/src/`, `tests/`, `data/` | Control evaluation, audit/finding persistence, remediation persistence, analytics, dashboard rendering and pipeline modules | Control, ControlAssessment, Finding, Evidence metadata/reference, Remediation, AuditEvent, Metric | Implemented prototype. Tests exist; this review did not execute them or inspect a runtime database. |
| GRC Executive Dashboard | `projects/grc-automation-lab/dashboards/grc-executive/grc_executive_dashboard.html` | Static HTML executive reporting prototype | Reporting / Metric presentation | Published prototype; not a centralized GRC workflow or production service. |
| Vulnerability Management Dashboard | `projects/grc-automation-lab/dashboards/vulnerability-management/vulnerability_executive_dashboard.html` and README | Browser-side CSV import, indicators, filtering, search, export and print | Vulnerability reporting / presentation | Published CSV/browser prototype. No direct scanner API ingestion, persistent remediation audit trail or central multi-user register. |
| Cyber GRC Risk Register | `src/risk_register.py`, `data/risk_register.csv`, `tests/test_risk_register.py` | CSV field validation, duplicate ID detection, 1–5 probability/impact validation and illustrative score bands | Risk, RiskAssessment starter | Initial implementation. Score is ordinal probability × impact, not a calibrated enterprise method; no residual-risk or acceptance decision. |
| SAP GRC SoD Lab | `projects/sap-grc-sod-lab/src/sod_analyzer.py`, `data/`, `tests/` | Synthetic user/function assignments, configurable conflict rules, CSV findings marked `REQUIRES_REVIEW` | Identity/access, Control, Finding review | Implemented prototype. No SAP connection, official SAP ruleset, fraud conclusion or automated mitigation approval. |
| SQLite schema profiler | `tools/grc_sqlite_profiler.py`, `tests/test_grc_sqlite_profiler.py` | Read-only schema/object/index/FK/row-count/migration metadata inspection; avoids returning business records | Data quality, schema inventory, migration assurance support | Implemented utility with tests. Runtime use and current test results were not verified in this review. |
| Cybersecurity Research catalog | `projects/cybersecurity-research/README.md` | Research program catalog, track charters/status, method and scientific maturity gates | Research coordination; potential future assurance inputs | Active research coordination. It does not establish that individual scientific contributions are novel or validated. |
| AI Cyber Risk Governance | `projects/ai-cyber-risk-governance/README.md` | Intended inventory, classification, governance controls and human review scope | AI_System, AIUseCase, governance/oversight | Planned; no implementation files in this project directory. |
| SAP Security Lab | `projects/sap-security-lab/README.md` | Intended SAP authorization/role and access-review scope | Identity, access governance | Planned; no implementation files in this project directory. |
| TPRM, DLP, Data Governance, ESG, AI Security | Root README, roadmap and target architecture | Scope and target descriptions | Supplier, SupplierAssessment, DLPEvent, DataAsset, ESG evidence, AIThreat/AISecurityAssessment | Planned or conceptual; no dedicated implementation is established by this tree review. |
| Scanner-agnostic vulnerability ingestion | CRISC-VM-001 R0.1 | Source registry, adapters, normalization, correlation and staged delivery design | ScannerSource, ScannerConnector, ScannerIntegrationRun, VulnerabilityObservation | Architecture only. Greenbone/OpenVAS and Tenable adapters are not implemented. |

## 4. Test and CI configuration — not an execution result

The tracked workflow `.github/workflows/grc-tests.yml` is configured to:

1. Set up Python 3.13.
2. Run GRC Automation Lab unittest discovery.
3. Run root unittest discovery (including risk-register and SQLite-profiler tests).
4. Run SAP GRC SoD unittest discovery.
5. Run Python compilation checks for the listed source directories.

This is evidence that test commands are configured in CI, not evidence that they passed for this review or that every behavior is validated. No tests were executed as part of this mapping revision. The workflow is not a substitute for reviewing the latest run associated with a specific commit.

The historical R0.1 statement that CI ran only GRC Automation Lab tests is stale against the current workflow and must be treated as a historical observation, not a current defect.

## 5. Documentation reconciliation and findings

### 5.1 Root README and tracked tree

The root README's illustrative repository tree lists `requirements.txt`, but no such file exists in the inspected 52-file tree. Treat this as a documentation inconsistency; this revision does not create a dependency file or infer which dependencies should be declared.

### 5.2 SAP SoD maturity

The earlier R0.1 inconsistency is resolved in the current project README: it explicitly states **Implemented prototype — synthetic data only**, describes the analyzer and tests, and states that production SAP integration and automated approval are not present.

### 5.3 Vulnerability dashboard boundaries

The current GRC Lab README explicitly limits the dashboard to imported CSV data processed in the browser. It states that direct Tenable/API ingestion, persistent remediation audit trail, centralized multi-user remediation register and independently verified evidence storage are not implemented. Keep this as a reporting prototype, separate from scanner ingestion and the GRC SQLite lifecycle.

### 5.4 CI coverage

The current workflow includes GRC Automation Lab, root tests, SAP SoD tests and compile checks. This is broader than the R0.1 description. Actual run status remains unverified here.

### 5.5 Shared data model and physical implementation

CRISC-DATA-001 remains a logical model, not a deployed shared database or approved physical schema. Existing source tables, CSVs and IDs must be mapped with their native semantics retained. The presence of a canonical entity in the model does not establish implementation.

### 5.6 Remediation models and evidence

MAP-002 R0.1 identifies two distinct SQLite models:

- `remediation_records` / `remediation_history`
- `remediation_cases` / `remediation_events`

They have different keys, semantics and consumers. No consolidation or interchangeability is inferred. Likewise, evidence CSV rows and references are metadata; they do not establish artifact custody, integrity, retention or independent verification.

### 5.7 R08 lifecycle migration work

No R08 migration-lab path or source package appears in the inspected tracked `main` tree. This does not establish that local or untracked work does not exist. R08 static review and D01–D06 remain outside this repository inventory and must not be marked executed or validated by this document.

## 6. Canonical target gaps

| Domain | Current state | Required mapping/design work |
|---|---|---|
| Organization / BusinessUnit / BusinessProcess | Business labels and free-text context in source records | Stable identifiers, ownership and process scope |
| Asset / DataAsset | No shared inventory | Asset identity, owner, classification, criticality and lineage |
| Risk / RiskAssessment | Starter CSV register | Methodology/version, inherent/residual distinction, confidence and accountable decisions |
| Requirement / Control / ControlAssessment | Control CSV and evaluation code | Requirement identity/version, applicability and dated assessment semantics |
| Finding / Evidence / Remediation | Strongest current implementation in GRC Lab | Cross-domain identity, evidence artifact references and remediation-model reconciliation |
| Vulnerability / Observation / ScannerSource | CSV/browser dashboard only | Source adapters, immutable observations, correlation and provenance |
| Supplier / SupplierAssessment / FourthParty | Planned | Supplier/service inventory, CSRA, concentration and fourth-party relationships |
| DLPEvent / PolicyViolation / Investigation | Planned | Separate telemetry, policy outcome and investigation lifecycle |
| AI_System / AIUseCase / AIThreat | Governance scope only | Distinct AI governance inventory and technical AI security assurance |
| Metric / MetricObservation / MetricThreshold | Existing analytics and dashboard indicators | Shared metric dictionary, formulas, lineage, thresholds, owners and quality |
| Decision / Approval / AuditEvent | Partial audit/remediation histories | Explicit accountable decision and approval semantics across domains |

## 7. Recommended mapping sequence

1. **MAP-P0 — Preserve this baseline:** review R0.2 against the repository tree and correct any inaccurate maturity statements before merge.
2. **MAP-P1 — GRC and remediation semantics:** continue MAP-002 read-only profiling and crosswalk design; preserve both remediation models.
3. **MAP-P2 — Risk and SoD mappings:** formalize source IDs, rule provenance, review outcomes and limitations without treating illustrative scoring or SoD matches as enterprise decisions.
4. **MAP-P3 — Vulnerability source contract:** define sanitized CSV/XML source mappings, observation identity and provenance before implementing any adapter.
5. **MAP-P4 — Cross-domain target design:** prioritize TPRM, Data Governance, DLP, AI Governance/AI Security, ESG and resilience as separate domain models.
6. **MAP-P5 — Physical schema gate:** require an approved physical design, migration/backward-compatibility plan, synthetic fixtures, regression evidence and explicit change authorization before schema or code changes.

## 8. Change control and acceptance

- This revision is additive; R0.1 remains unchanged as a historical baseline.
- No source code, CSV, dashboard, schema, migration, runtime database or production environment was changed or tested.
- No test is upgraded to PASS by this document.
- No production integration, enterprise deployment, certification or complete compliance claim is made.
- Any code, data, schema or runtime change requires a separate reviewed plan and explicit authorization.
- Merge to `main` requires separate review and explicit approval.

## 9. Change log

- **R0.2 (2026-11-30):** re-baselines the repository against `main@9a85d5e`; records the 52-file tracked inventory; updates component maturity, CI configuration and documentation inconsistencies; preserves the historical R0.1 observations; and keeps R08 outside the published baseline pending source review.
