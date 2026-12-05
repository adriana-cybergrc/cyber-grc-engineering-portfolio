# Portfolio Risk Register — Cyber GRC Engineering

**Document ID:** CRISC-RISK-001  
**Version:** 0.1 — proposed baseline  
**Status:** Draft for review; not an approved enterprise risk assessment  
**Scope:** Public Cyber GRC Engineering portfolio, repository artifacts, demonstrations, research scaffolds, and the associated publication workflow  
**Data classification:** Public-safe, scenario-based portfolio governance record

## 1. Purpose and interpretation

This register consolidates portfolio-level risk scenarios that are not represented by the four-row synthetic example in `data/risk_register.csv`. It is intended to support governance of the portfolio itself: artifact integrity, evidence quality, data handling, prototype operation, publication, and the boundaries of AI-assisted analysis.

This document is a **structured risk inventory**, not a completed risk assessment. No likelihood, impact, inherent severity, residual severity, risk appetite, or acceptance decision is assigned here. Those values require an explicitly approved assessment method, defined scales, evidence, scope, reference date, and accountable human review.

The four synthetic records in `data/risk_register.csv` remain a separate coding example. Its probability × impact score and risk bands are illustrative and must not be treated as this portfolio's assessed risk position.

## 2. Assessment conventions

| Field | Convention |
|---|---|
| Risk statement | Expressed as cause → uncertain event → consequence |
| Domain | Portfolio capability or governance area affected |
| Current evidence / control | Only repository artifacts or known constraints; presence does not prove effectiveness |
| Likelihood | **Not assessed** until an approved scale, time horizon, and evidence are defined |
| Impact | **Not assessed** until impact dimensions and scale are approved |
| Inherent rating | **Not assessed**; no arithmetic or qualitative band inferred |
| Treatment | Proposed direction for review, not an approved treatment plan |
| Residual rating | **Not assessed**; no reduction is inferred from planned or existing artifacts |
| Owner | Proposed accountable role, not a named assignee |
| Status | Open — assessment pending, unless explicitly updated through review |

Recommended assessment dimensions, to be approved before scoring: confidentiality, integrity, availability, safety, legal/regulatory exposure, financial impact, operational disruption, stakeholder trust, and research validity. Define the assessment horizon and impact thresholds before applying a likelihood/impact matrix.

## 3. Portfolio risk inventory

| ID | Domain | Cause | Risk event | Potential consequence | Current evidence / control boundary | Likelihood | Impact | Inherent rating | Proposed treatment | Proposed owner role | Indicator / trigger | Residual rating | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PR-001 | Risk governance and methodology | Illustrative scoring and incomplete risk context are reused beyond their intended demonstration scope | A portfolio user interprets synthetic scores as calibrated enterprise risk ratings or treats an unassessed risk as accepted | Misleading prioritization, unsupported management conclusions, and inappropriate risk decisions | `data/risk_register.csv` and `src/risk_register.py` explicitly describe illustrative scoring; no residual-risk, appetite, or acceptance logic | Not assessed | Not assessed | Not assessed | Maintain separation between demo scoring and portfolio assessment; approve method, scales, horizon, and decision authority before scoring | Portfolio Risk Governance | Any external reuse of demo scores; missing method/version metadata | Not assessed | Open — assessment pending |
| PR-002 | Vulnerability and exposure reporting | CSV-only ingestion, inconsistent source fields, or stale imported data | Dashboard indicators are calculated from incomplete, duplicated, mis-mapped, or outdated vulnerability records | Exposure is understated or overstated; remediation priorities and SLA escalations become unreliable | VulnOps is a browser-side CSV prototype; direct scanner APIs, scheduled ingestion, canonical database, and centralized workflow are not implemented | Not assessed | Not assessed | Not assessed | Define source contract, required fields, date semantics, duplicate handling, freshness metadata, and reconciliation controls before operational use | Vulnerability Management Product Owner | Missing required columns; duplicate finding IDs; stale source timestamp; rejected records | Not assessed | Open — assessment pending |
| PR-003 | Remediation assurance | Status labels such as Fixed/Resolved are treated as proof of closure | A finding is reported as remediated without authoritative evidence and independent verification | Residual exposure remains while management reporting indicates closure | Dashboard explicitly states that Fixed is not independently validated; no independent verification capability is provided | Not assessed | Not assessed | Not assessed | Separate remediation state from verification state; require evidence reference, verifier, timestamp, and verification result in the authoritative workflow | Remediation Control Owner | Fixed records without verification evidence; repeated reopenings | Not assessed | Open — assessment pending |
| PR-004 | Executive reporting and analytics | Static HTML snapshots are not regenerated or reconciled with the latest analytical execution | Executive indicators or run history remain stale while presented as current | Decisions are made using outdated counts, severity distribution, overdue items, or evidence status | GRC dashboard HTML contains a static Run 6 snapshot dated 2026-10-23; later lab context records Run 9 on 2026-10-27, but a current export/reconciliation artifact has not been verified in this branch review | Not assessed | Not assessed | Not assessed | Show an explicit snapshot date and run ID; generate from a reproducible export; block publication when freshness or source reconciliation fails | GRC Analytics Owner | Snapshot older than approved freshness threshold; dashboard/run mismatch | Not assessed | Open — assessment pending |
| PR-005 | Publication and service availability | Public route, artifact path, or deployment state is unavailable or misaligned with repository paths | A published dashboard URL returns an error or serves an outdated artifact | Portfolio demonstration becomes inaccessible or misrepresents delivery status | GitHub Pages is enabled; workflow `47465962739` successfully deployed `main` commit `66d6ceb8e8fbf60713769e947584489a2aace7ab`. Public route HTTP/browser reachability remains unverified; the maintenance branch is not deployed | Not assessed | Not assessed | Not assessed | Verify both public routes from a normal browser/HTTP client; keep source-file fallback links; redeploy only after approved merge and verify deployed commit | Repository Maintainer | Pages build failure; HTTP non-success; deployed commit differs from approved commit | Not assessed | Open — assessment pending |
| PR-006 | Evidence integrity and traceability | Data transformations, generated reports, or review decisions lack source lineage and version metadata | A reported indicator or conclusion cannot be traced to the input, transformation, execution, and reviewer | Auditability and reproducibility are weakened; unsupported assurance claims may be made | Portfolio standards emphasize provenance and reproducibility; current dashboards are standalone prototypes and do not establish a complete end-to-end evidence chain | Not assessed | Not assessed | Not assessed | Record source file/version/hash, schema version, execution ID/time, transformation version, validation outcome, and reviewer for published snapshots | Evidence & Assurance Engineering | Missing lineage metadata; unexplained output changes; irreproducible result | Not assessed | Open — assessment pending |
| PR-007 | Data protection and public repository | Sensitive or production-derived data is imported into public demonstrations or committed to repository history | Confidential vulnerability, asset, supplier, personal, or audit information is disclosed | Security exposure, privacy breach, contractual impact, and reputational harm | Documentation directs use of synthetic/sanitized data and prohibits publishing secrets and confidential vulnerability details; no automated secret/data-loss scanning result is asserted here | Not assessed | Not assessed | Not assessed | Enforce synthetic/sanitized-only public fixtures; inspect staged content and history; apply secret scanning and data review before publication | Repository Security Reviewer | Secret scan alert; real hostname/IP/user/supplier data in a public artifact | Not assessed | Open — assessment pending |
| PR-008 | AI governance and human authority | AI-assisted analysis is granted authority beyond bounded decision support | An AI output is treated as approval, risk acceptance, or authorization of a consequential action | Unaccountable decisions, control bypass, and loss of human governance | Portfolio design constraint: AI must not accept risk or approve consequential actions; no deployed autonomous decision authority is claimed | Not assessed | Not assessed | Not assessed | Enforce explicit human approval gates, role separation, action logging, and refusal of unauthorized state transitions | AI Governance Owner | Automated approval/acceptance path; missing accountable reviewer | Not assessed | Open — assessment pending |
| PR-009 | Third-party and supply-chain risk | Supplier evidence is incomplete, stale, or not independently validated | A supplier dependency is treated as adequately controlled without sufficient evidence | Concentration, service disruption, security, privacy, or compliance exposure is missed | TPRM capability remains a proposed portfolio direction; no completed supplier assurance engine is claimed | Not assessed | Not assessed | Not assessed | Define supplier criticality, evidence admissibility, reassessment cadence, dependency mapping, and exception governance before implementation | Third-Party Risk Owner | Critical supplier with expired/missing evidence; unreviewed material change | Not assessed | Open — assessment pending |
| PR-010 | Green GRC and ESG evidence | Environmental data lineage, estimation assumptions, or uncertainty are not preserved | A sustainability conclusion is published from evidence that is incomplete, incomparable, or methodologically weak | Misleading ESG disclosure and assurance conclusions | ESG Evidence & Risk Assurance Engine is Planned; P18 Pillar E is Proposed; neither is represented as a completed engine | Not assessed | Not assessed | Not assessed | Require source provenance, boundary/method version, uncertainty propagation, admissibility criteria, and human review before any conclusion is published | ESG Assurance Research Owner | Missing source lineage; method change without restatement; unquantified uncertainty | Not assessed | Open — assessment pending |

## 4. Governance workflow

1. Confirm scope, assessment horizon, affected objectives, and risk owner.
2. Validate the cause–event–consequence statement and supporting evidence.
3. Approve likelihood and impact scales, including thresholds and impact dimensions.
4. Assess inherent exposure before crediting controls.
5. Record controls with implementation evidence and operating-effectiveness evidence separately.
6. Define treatment, accountable owner, due date, dependencies, and acceptance authority.
7. Assess residual exposure only after control evidence and treatment assumptions are reviewed.
8. Compare residual exposure with an approved appetite/tolerance statement; escalate exceptions.
9. Set indicators, trigger thresholds, review cadence, and change events.
10. Preserve the decision record, reviewer, timestamp, method version, and evidence references.

## 5. Minimum record schema for future structured implementation

`risk_id`, `title`, `domain`, `project_ref`, `cause`, `event`, `consequence`, `asset_or_objective`, `assessment_scope`, `assessment_horizon`, `likelihood_raw`, `likelihood_scale_version`, `impact_raw`, `impact_scale_version`, `impact_dimensions`, `inherent_rating`, `control_refs`, `control_evidence_refs`, `treatment_option`, `treatment_plan`, `owner_role`, `due_date`, `indicators`, `trigger_thresholds`, `residual_rating`, `appetite_reference`, `acceptance_decision`, `decision_authority`, `review_date`, `status`, `evidence_lineage`, `method_version`.

The schema is a design proposal. It does not imply a database, workflow, or scoring engine has been implemented.

## 6. Review and approval record

| Review item | State |
|---|---|
| Inventory structure | Approved by user for portfolio documentation |
| Scenario descriptions | Approved by user for the current portfolio scope |
| Likelihood and impact scales | Not approved |
| Inherent ratings | Not assessed |
| Control effectiveness | Not assessed |
| Residual ratings | Not assessed |
| Risk appetite / tolerance | Not defined in this document |
| Risk acceptance | Not performed |
| Named owners | Not assigned |
| Next review | Required before adoption |

**Approval boundary:** approval covers the inventory structure and the ten scenario descriptions for portfolio documentation. It does not approve likelihood/impact scales, ratings, control effectiveness, residual-risk reduction, appetite/tolerance, treatment plans, named ownership, or risk acceptance. Those remain unassessed or unassigned until supported by evidence and accountable review.
