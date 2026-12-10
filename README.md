# CRISC — Enterprise AI-Driven Cyber GRC Engineering

**Portfolio risk register:** [Portfolio Risk Register — draft](docs/PORTFOLIO_RISK_REGISTER.md) · **Dashboard review:** [Dashboard and Publication Review R0.1](docs/DASHBOARD_PUBLICATION_REVIEW_R0.1.md)


**Enterprise Risk Governance · Cybersecurity GRC · Assurance Engineering · Responsible AI · Evidence Integrity**

An independent engineering and applied-research portfolio exploring how enterprise cyber risk, governance requirements, controls, and evidence can be made more traceable, testable, reproducible, and decision-useful.

> **Portfolio status:** This repository combines existing engineering artifacts, published prototypes, documented projects, proposed research scaffolds, and planned or proposed roadmap capabilities. It is not presented as a deployed enterprise platform. A repository path, dashboard, document, test file, or public URL does not by itself establish production readiness, control effectiveness, certification, or organizational adoption.

---

## 1. Mission and positioning

The portfolio explores how cybersecurity governance and enterprise risk requirements can be translated into engineering mechanisms that support:

- structured risk identification, assessment, treatment, and monitoring;
- control objectives, implementation logic, testing, and evidence traceability;
- vulnerability and remediation lifecycle governance;
- auditability of records, changes, findings, and accountable decisions;
- data, AI, supplier, and sustainability risk governance;
- technical demonstrations and research under explicit assumptions and limitations.

The central design principle is **anticipatory assurance**: identify uncertainty, evidence gaps, control weaknesses, and emerging exposure early enough to support accountable intervention.

Anticipation is not deterministic prediction. Scenario analysis, statistical modeling, or simulation can inform decisions under uncertainty; they do not establish future events as facts and do not transfer decision authority to automated systems.

**CRISC** is used as a risk-oriented portfolio framing. This repository does not, by that label alone, claim ISACA certification, organizational adoption of a CRISC process, or independent assurance of any artifact.

## 2. Portfolio scope and reference architecture

The portfolio is organized as connected domains. This domain map expresses strategic scope and repository evidence; it does not imply that every domain has a complete implementation.

| Domain | Intended scope | Evidence and current boundary |
|---|---|---|
| Enterprise Risk & CRISC | Risk scenarios, assessment, treatment governance, risk-to-control traceability | Initial risk-register example is documented; scoring is illustrative and does not establish calibrated enterprise risk measurement or approved appetite |
| Cybersecurity GRC & Audit | Governance workflows, controls, findings, remediation, evidence, audit history | GRC Automation Lab exists; detailed implementation and historical validation claims require current repository-level verification |
| Vulnerability & Exposure Management | Finding lifecycle, prioritization, remediation oversight, executive reporting | CSV-based browser dashboard prototype exists; scanner integrations and centralized remediation workflow are not implemented in the documented scope |
| Identity, SAP Security & SoD | Authorization concepts, role/function analysis, segregation-of-duties conflict detection | SAP Security Lab is Planned; SAP GRC SoD Lab is an Implemented prototype using synthetic data |
| AI & Digital Risk Governance | AI inventory, risk and control assessment, oversight, bounded orchestration | AI Cyber Risk Governance is Planned; no deployed AI governance platform or agentic orchestrator is established by the reviewed sources |
| Cybersecurity Research | Research questions and technical investigations concerning AI security, evidence, provenance, and infrastructure | Research index exists; three linked initiatives are Scaffold — proposed, not scientifically validated |
| Data Governance & Trust | Data quality, ownership, stewardship, lineage, integrity, and provenance | Planned portfolio direction; no completed integrated Data Trust capability is established by the reviewed sources |
| Third-Party & Supply-Chain Risk | Supplier criticality, due diligence, control evidence, dependencies, concentration, and reassessment | Pillar D is Proposed in the separate P18 review; it is not part of the three-pillar main-roadmap baseline |
| Green GRC & ESG Assurance | Sustainability indicators, source evidence, methodology, lineage, estimates, uncertainty, and disclosure assurance | Root README lists an ESG Evidence & Risk Assurance Engine as Planned; the broader P18 Pillar E is Proposed. Neither is represented as a completed engine |
| Incident Response & Business Resilience | Incident lifecycle, response evidence, continuity, recovery, and resilience reporting | Planned under the main roadmap's Security Capabilities pillar |
| AI Safety and Agentic Governance | Authority boundaries, identity, permissions, segregation of duties, human oversight, and traceability | Architecture and roadmap direction only; no deployed autonomous or multi-agent capability is claimed |

### Cross-domain reference architecture

The intended architecture connects:

1. **Risk context:** business objectives, assets, dependencies, obligations, and risk scenarios.
2. **Control system:** requirements, control objectives, ownership, implementation, and test criteria.
3. **Evidence system:** source, provenance, collection, transformation, validation, retention, and admissibility.
4. **Assurance system:** test results, exceptions, uncertainty, limitations, and review records.
5. **Analytics and reporting:** source-linked indicators, risk movement, remediation status, and reporting periods.
6. **Governed AI capabilities:** bounded analysis, explanations, and recommendations based on authorized and validated data.
7. **Human accountability:** review, approval, risk acceptance, and authorization of consequential actions.

This is a target reference architecture. The complete integration of these layers is not asserted as implemented.

## 2.1 CRISC-RISK-001 Synthetic Evidence Fixture

[CRISC-RISK-001 — Synthetic Evidence Fixture](docs/evidence-fixtures/CRISC-RISK-001/README.md) is a documentary demonstration using fictional, synthetic records. It is not audit evidence, a validated CRISC methodology, proof of control implementation or effectiveness, or a claim of conformity with NIST or ISO references. The directory contains both the [English canonical edition](docs/evidence-fixtures/CRISC-RISK-001/CRISC-RISK-001_CR-001_Synthetic_Evidence_Pack_v0.2.8_EN.md), the [PT-BR localized edition](docs/evidence-fixtures/CRISC-RISK-001/CRISC-RISK-001_CR-001_Synthetic_Evidence_Pack_v0.2.8_PT-BR.md), and public contextual references. Its publication state is distinct from owner approval and any calibration freeze.

## 3. Existing projects and demonstrations

The following table separates delivery state, artifact type, and assurance evidence. Publication is a distribution state, not proof of validation.

| Project or artifact | Delivery status | Artifact type | Publication state | Assurance status |
|---|---|---|---|---|
| [GRC Automation Lab](projects/grc-automation-lab/README.md) | Existing project; current delivery status not reclassified | Engineering lab | Not established by the reviewed package | **Not Assessed** for current scope. The root README contains historical completed checklist items for remediation records, metadata, before/after snapshots, legacy audit-history compatibility, and an automated test suite; these were not re-executed or re-certified |
| [GRC Executive Dashboard source](https://github.com/adriana-cybergrc/cyber-grc-engineering-portfolio/blob/main/projects/grc-automation-lab/dashboards/grc-executive/grc_executive_dashboard.html) | Implemented (static prototype artifact) | Historical Run 6 snapshot; not live | Pages deployment unverified | **Not Assessed**. Synthetic data; the dashboard README describes CSV inputs and analytics through `src/grc_dashboard.py`. Publication does not establish data correctness or control effectiveness |
| [Vulnerability Management Dashboard](projects/grc-automation-lab/dashboards/vulnerability-management/README.md) | Implemented | CSV/browser prototype; source HTML in repository | Latest Pages deployment succeeded for `main` (`66d6ceb`); public HTTP route and this branch remain unverified | **Not Assessed** at formal project-assurance level. Limited prototype scenarios are described in the parent GRC Automation README; comprehensive automated assurance, durable persistence, and independent remediation verification are not established |
| [Cyber GRC Risk Register](projects/cyber-grc-risk-register/README.md) | Implemented (narrow example, as described by the project README) | Synthetic CSV and Python validation/scoring example | Not established by the reviewed package | **Not Assessed**. Scoring bands are illustrative; no calibrated methodology, residual-risk calculation, appetite determination, or risk acceptance is provided |
| [SAP Security Lab](projects/sap-security-lab/README.md) | Planned | Project specification | Not established by the reviewed package | **Not Assessed** |
| [SAP GRC Segregation of Duties Lab](projects/sap-grc-sod-lab/README.md) | Implemented | Rule-based prototype using synthetic data | Not established by the reviewed package | **Not Assessed**. Two unit-test scenarios are documented, but their execution result is not included; no production SAP integration or official ruleset is claimed |
| [AI Cyber Risk Governance](projects/ai-cyber-risk-governance/README.md) | Planned | Project specification | Not established by the reviewed package | **Not Assessed**. No deployed AI governance platform or validated control environment is established |
| [Cybersecurity Research](projects/cybersecurity-research/README.md) | Research index; linked initiatives are Proposed | Research index and linked Scaffolds | External repository links are present in the root README | **Not Assessed** scientifically. The index reports initial structural validation; scientific originality, mathematical correctness, and empirical validity are not established |

The table deliberately separates **delivery status**, **artifact type**, **publication state**, and **assurance status**. Where a source label is not one of the standardized delivery states, it is retained as a qualified source description rather than silently normalized.

### 3.1 GRC Automation Lab

The main roadmap identifies the GRC Automation Lab as an existing project and describes a portfolio context that includes Python, SQLite, remediation validation, analytics, dashboards, and automated tests. It also states that exact current capabilities and test results must be confirmed before publication.

The root README historically marks the following remediation capabilities as completed:

- persistent remediation records;
- remediation metadata and validation outcomes;
- before-and-after snapshots in remediation history;
- backward-compatible handling for legacy audit-history schemas;
- validation with an automated test suite.

These are preserved as historical repository documentation, not as a new test result or an independent assurance conclusion. Current behavior, test execution, and integrity controls must be verified against the actual code and reproducible results before stronger claims are made.

### 3.2 GRC Executive Dashboard

The dashboard is a separate executive reporting prototype. The dashboard documentation describes a standalone HTML artifact, analytical processing through `src/grc_dashboard.py`, CSV input sources, and synthetic demonstration data.

Its indicators should be interpreted according to the source data and analytical execution used to generate the published version. The dashboard is not a substitute for a controlled remediation register or formal audit mechanism.

### 3.3 Vulnerability Management Dashboard

The documented prototype supports:

- CSV import and export of filtered records;
- executive indicators for open and critical vulnerabilities, overdue SLA items, and records marked as fixed;
- filtering by country, severity, status, owner, and SLA;
- visual summaries, searchable inventory, and print-friendly reporting.

Its documented boundaries include:

- no direct Tenable API, OpenVAS/Greenbone connector, or other scanner connector;
- no scheduled or event-driven scan ingestion;
- no shared canonical vulnerability database;
- no persistent remediation record store;
- no centralized multi-user workflow or tamper-resistant audit trail;
- no independent remediation verification;
- browser-memory processing rather than durable record persistence.

A record marked **Fixed** is not automatically independently validated. Absence from a later scan is not, by itself, proof of remediation. Scanner severity is not equivalent to business risk. KPI accuracy depends on source-data quality, field mapping, status semantics, and deadline completeness.

The parent GRC Automation README documents prototype exercises with synthetic CSV scenarios, including standard and Portuguese-language headers, semicolon-delimited files, filtering, indicator updates, export, and print behavior. These are limited prototype checks, not comprehensive automated regression coverage or production assurance.

### 3.4 Cyber GRC Risk Register

The project README describes a synthetic CSV register, Python validation for mandatory fields, duplicate IDs and score ranges, and illustrative probability × impact scoring.

The example does not calculate residual risk, determine organizational risk appetite, or accept risk. The scoring bands are not a calibrated risk methodology. Those decisions require an approved methodology and an accountable human decision-maker.

### 3.5 SAP Security and SoD

The SAP Security Lab remains **Planned**.

The SAP GRC SoD Lab is documented as an **Implemented prototype** with synthetic user-to-business-function assignments, configurable illustrative conflict rules, Python-based detection, CSV findings, `REQUIRES_REVIEW` findings, and two unit-test scenarios.

The SoD prototype does not connect to SAP systems, use an official SAP ruleset, assess compensating-control effectiveness, or automate mitigation approval or access remediation. Findings are indicators requiring human review; they do not by themselves prove fraud or a policy violation.

The project-specific SoD README is the authoritative source for this narrow project status. Its **Implemented prototype** status takes precedence over the older root README row that labels the project Planned.

### 3.6 Cybersecurity Research

The research index identifies three separate initiatives:

- [AI Security Evidence Validity](https://github.com/adriana-cybergrc/ai-security-evidence-validity) — temporal validity of AI security evidence, assurance continuity, and selective revalidation;
- [AI Model Provenance Integrity](https://github.com/adriana-cybergrc/ai-model-provenance-integrity) — model provenance, artifact integrity, and transformation traceability;
- [AI Model Infrastructure Security](https://github.com/adriana-cybergrc/ai-model-infrastructure-security) — attack propagation, privilege relationships, and security boundaries across AI and enterprise infrastructure.

Each is labeled **Scaffold — proposed**. The research index records that initial repository scaffolds passed structural validation. This does not establish research novelty, mathematical correctness, empirical validity, or a scientific contribution. No thesis approval or final research conclusion is implied.

## 4. Main Master Roadmap baseline — Pillars A, B, and C

The authoritative baseline for the main portfolio roadmap is:

`docs/CYBER_GRC_ENGINEERING_MASTER_ROADMAP.md`

It defines three pillars. Its strategic phases are dependency-driven and do not imply that every planned capability has started or become operational.

### Pillar A — Core Platform

| Workstream | Baseline status | Scope |
|---|---|---|
| A1. GRC Automation & Remediation Assurance | Existing project; functionality must be verified against the current repository | GRC assessment and finding workflows, persistent remediation records, corrective-action validation, execution history, auditability, analytics, and dashboards |
| A2. Cyber Risk Data Model | Planned | Common entities and relationships for assets, risks, controls, findings, evidence, owners, remediation plans, and decisions |
| A3. Policy-to-Control-as-Code | Planned | Traceable mapping from policy requirements to control objectives, machine-testable rules, results, and evidence |
| A4. Risk Analytics & Integrated Reporting | Partially supported by existing analytics and dashboards; cross-project integration Planned | Validated findings and risk indicators, remediation and evidence completeness, operational and executive reporting |

### Pillar B — Security Capabilities

| Workstream | Baseline status | Scope |
|---|---|---|
| B1. Intelligent Vulnerability Management | Roadmap documented; staged implementation Planned | Vulnerability normalization, asset context, remediation ownership, SLA status, validation evidence, and traceable reporting |
| B2. Threat Intelligence & Risk Prioritization Lab | Planned | Public and authorized threat intelligence, source freshness, CVE and exploitation signals, ATT&CK mapping where supported, deterministic prioritization, and traceable rationale |
| B3. IAM Risk Engineering | Planned | Excessive privilege, segregation-of-duties, identity lifecycle, access review evidence, and remediation workflows |
| B4. DevSecOps & API Security | Planned | Secure delivery checks, API authentication and authorization, input validation, exposure risk, and security gates |
| B5. Cloud Configuration & Risk Assurance | Planned | Synthetic configuration assessments, explicit rules, exceptions, evidence, and framework mappings |
| B6. Incident Response & Resilience | Planned | Incident lifecycle, severity, ownership, escalation, response evidence, lessons learned, and resilience reporting |

### Pillar C — AI & Autonomous Assurance

The main roadmap baseline names Pillar C **AI & Autonomous Assurance**. Its workstreams are all Planned:

- **C1. AI Asset Inventory & Shadow AI Governance:** inventory, ownership, purpose, data categories, provider, risk classification, and evidence-based governance-gap identification.
- **C2. AI Risk & Control Assessment:** AI use-case risk scenarios, control objectives, governance, privacy, security, transparency, human oversight, evidence, and accountable decisions.
- **C3. Agentic GRC Orchestrator:** controlled retrieval, evidence-grounded explanations, SLA and remediation-plan monitoring, recommendations, authorized actions, and traceable tool activity.

The orchestrator must not replace deterministic rules or assume authority to accept business risk. AI outputs must remain distinguishable from source facts and approved decisions.

### Main roadmap implementation phases

1. **Phase 1 — Stabilize the Core Platform**
2. **Phase 2 — Risk Data and Threat-Informed Vulnerability Management**
3. **Phase 3 — Identity, Policies and Engineering Security**
4. **Phase 4 — Incident Response and Integrated Assurance**
5. **Phase 5 — AI Governance and Controlled Orchestration**

These five phases belong to the main roadmap baseline. The P18 review's seven-phase sequence is a separate review artifact and is not substituted for this baseline.

## 5. P18 roadmap review — separate proposed and planned extensions

The following file is a distinct review document:

`docs/CYBER_GRC_ENGINEERING_MASTER_ROADMAP_P18_REVIEW.md`

It expands the portfolio architecture and proposes or plans additional capabilities. Unless separately approved, these additions must remain identified as review-stage content rather than silently merged into the three-pillar main-roadmap baseline.

### P18 changes to the baseline architecture

- Pillar C is retitled **AI Governance, Assurance & Orchestration** and explicitly treated as a transversal capability across portfolio domains.
- The review expands the shared risk data model to include suppliers, contractual dependencies, ESG indicators, reporting boundaries, source systems, lineage, transformations, data quality, and the distinction between facts, estimates, assumptions, AI analysis, recommendations, and approved decisions.
- It strengthens vendor-agnostic integration, provenance, freshness, and the separation of deterministic calculations from AI-generated analysis.

### P18 additions and their exact review status

| P18 review item | Status in P18 review | Interpretation in this README |
|---|---|---|
| Pillar D — Third-Party Risk & Supply Chain Assurance | **Proposed** | Review-stage pillar; not represented as an approved or implemented baseline capability |
| Pillar E — ESG Risk & Evidence Assurance | **Proposed** | Review-stage pillar; not represented as an approved or implemented baseline capability |
| Cross-Cutting Capability — Document, Policy & Framework Governance | **Proposed** | Review-stage governance capability |
| Cross-Cutting Capability — Intelligent Analytics & Dashboard Automation | **Planned** | Planned capability in the P18 review; existing dashboard prototypes do not satisfy the target scope |

The root README separately lists an **ESG Evidence & Risk Assurance Engine** as Planned. This project-level roadmap entry is retained as a root README claim; it is not used to change the P18 Pillar E status from Proposed. The two statements are kept distinct until a formal reconciliation decision defines their relationship.

### P18 implementation review sequence

The P18 review presents the following seven-phase sequence:

1. **Phase 1 — Stabilize the Core Platform** — expanded to include baseline AI governance requirements, AI inventory boundaries, accountability, and evidence requirements for AI-assisted outputs.
2. **Phase 2 — Risk Data and Threat-Informed Vulnerability Management**
3. **Phase 3 — Identity, Policies and Engineering Security**
4. **Phase 4 — Incident Response and Integrated Assurance**
5. **Phase 5 — Third-Party Risk and ESG Assurance**
6. **Phase 6 — AI Governance Maturity and Cross-Domain Adoption**
7. **Phase 7 — Intelligent Analytics and Dashboard Automation**

This is the P18 review sequence, not a declaration that the new pillars or cross-cutting capabilities have been approved, implemented, or validated.

## 6. Technology and implementation approach

The reviewed project documentation identifies the following technologies across selected portfolio components:

| Technology | Documented use |
|---|---|
| **Python** | Data validation, analytics, persistence, automation, and SoD analysis |
| **SQLite** | Structured storage in selected GRC components |
| **HTML, CSS, JavaScript** | Browser-based dashboard prototypes |
| **CSV** | Selected demonstration inputs, outputs, and interchange |
| **Git and GitHub** | Version control, repository documentation, and collaboration |
| **GitHub Actions** | Automated workflows where configured |
| **Automated tests** | Repeatable checks for selected implemented behavior |

Not every project uses every technology. A technology appearing in portfolio documentation does not establish its use in every component.

**Julia is not evidenced as an implemented technology in the reviewed source package.** It may be considered as a complementary research and analytical language, but Julia-based Monte Carlo, optimization, or uncertainty-propagation capabilities must remain unclaimed as implemented until corresponding project files, tests, and reproducible execution evidence are reviewed.

## 7. AI governance, security, safety, and agentic boundaries

The portfolio distinguishes:

- **AI security:** protection of AI models, data, interfaces, tools, identities, connectors, and infrastructure.
- **AI governance:** accountability, policies, roles, risk ownership, lifecycle oversight, and assurance.
- **AI safety:** prevention or reduction of harmful, unreliable, or uncontrolled system behavior.
- **Agentic governance:** authority boundaries, identity, permissions, tool access, segregation of duties, approval gates, monitoring, and revocation.

The P18 review treats AI as a transversal capability. This does not mean unrestricted autonomy or an implemented multi-agent architecture.

Any future AI-assisted workflow should:

- use authorized, least-privilege data and tool access;
- preserve source references, context, and transformation history where appropriate;
- distinguish source facts from model-generated analysis and recommendations;
- expose uncertainty, missing data, and conflicting evidence;
- require human review and authorization for consequential actions;
- preserve proportionate records of tool calls, approvals, outcomes, and exceptions.

AI must not independently accept enterprise risk, approve material exceptions, authorize consequential remediation, or replace accountable decision-makers.

## 8. Frameworks, standards, and reference models

The root README identifies the following references as relevant to selected portfolio work:

| Reference | Potential application |
|---|---|
| NIST Cybersecurity Framework 2.0 | Cybersecurity governance and outcomes |
| NIST SP 800-30 | Risk assessment |
| NIST SP 800-53 | Security and privacy control reference |
| ISO/IEC 27001 and 27002 | Information security management and controls |
| ISO/IEC 27005 | Information security risk management |
| ISO/IEC 27035 | Incident management |
| ISO/IEC 27701 | Privacy information management |
| ISO/IEC 42001 | AI management systems |
| NIST AI RMF | AI risk management |
| COBIT 2019 | Enterprise governance and management of information and technology |
| DAMA-DMBOK | Data management and governance concepts |
| MITRE ATT&CK and MITRE ATLAS | Adversary behavior and AI-system threat knowledge |
| OWASP Top 10, API Security Top 10, and GenAI guidance | Application, API, LLM, and agent security |
| ESRS and GRI | Sustainability reporting references |

The P18 review's reference catalogue broadens or updates the references under consideration, including ISO 31000, ISO/IEC 27014, ISO/IEC 27090:2026, ISO/IEC 27036, NIST SP 800-161 Rev. 1 Update 1, ISO 22301, and IFRS S1/S2. These references are recorded as part of the P18 review and are not, by their inclusion, evidence of an approved mapping or implemented control.

For every project, verify the applicable edition, publication, authoritative source, jurisdiction, scope, licensing conditions, and retrieval date before using a reference in a control mapping or assurance claim. A reference list does not establish compliance, certification, conformance, or independent assurance.

## 9. Delivery, assurance, and artifact-status model

The portfolio standards P18 review requires three distinct dimensions. They must not be collapsed into a single maturity label.

### 9.1 Delivery status

| Status | Meaning |
|---|---|
| **Proposed** | Under consideration and not yet approved as a committed roadmap objective |
| **Planned** | Accepted as a roadmap objective, but implementation has not started |
| **In Progress** | Implementation has started, but the declared scope is incomplete |
| **Partially Implemented** | Some declared capabilities exist, but material parts of the target scope remain incomplete |
| **Implemented** | The declared scope exists in the repository; this does not establish successful validation, production readiness, or organizational adoption |

### 9.2 Assurance status

| Status | Meaning |
|---|---|
| **Not Assessed** | No documented assessment has been completed for the declared scope |
| **Under Validation** | Tests, reviews, or evidence checks are in progress |
| **Validated** | Specified validation activities passed for the declared scope, with reproducible results and supporting evidence |
| **Failed / Needs Remediation** | Validation identified failures, material gaps, or unresolved issues |

Assurance claims must identify the assessed scope, method, evidence, and execution date, as applicable. Validation is time- and scope-bound. It must not be generalized beyond the evidence obtained.

### 9.3 Artifact type

Describe the nature of the artifact separately, for example:

- Conceptual Architecture;
- Research Direction;
- Scaffold;
- Prototype;
- Technical Demonstrator.

A scaffold or prototype may be an implemented repository artifact without representing an implemented enterprise capability.

### 9.4 Publication and operational state

Publication is a distribution state, not a delivery or assurance status. Public availability does not establish completeness, validation, production readiness, or organizational adoption.

Finding, remediation, exception, control-assessment, and approval lifecycles retain their own definitions and evidence requirements. A finding marked **Validated** does not imply that the overall project has been validated.

## 10. Evidence, validation, and research governance

Every material claim should be traceable to an identifiable source and bounded by the evidence actually obtained.

Where applicable, record:

- requirement, risk, control objective, or research question;
- source system, source identifier, owner, and collection timestamp;
- data quality, freshness, provenance, and transformation history;
- assumptions, estimates, missingness, uncertainty, and limitations;
- method, test case, acceptance criterion, execution date, and result;
- finding, exception, remediation, reviewer, and authorized decision;
- model, software, dependency, and environment versions for reproducible experiments.

Distinguish automated tests, manual checks, static reviews, analytical assessments, and independent assurance. Do not infer successful validation from code presence, screenshots, demonstrations, expected behavior, or a roadmap entry.

Research initiatives should additionally document research questions, falsifiable hypotheses or propositions where applicable, prior work, competing explanations, baselines, datasets, experimental protocols, metrics, statistical assumptions, uncertainty, reproducibility, threats to validity, negative results, and rejection criteria.

Experimental success with synthetic data or in a local environment does not establish real-world effectiveness or organizational assurance.

## 11. Repository navigation

The following is a logical map of the project and documentation paths identified in the reviewed source package. It is not an exhaustive filesystem inventory.

```text
cyber-grc-engineering-portfolio/
├── docs/
│   ├── evidence-fixtures/
│   │   └── CRISC-RISK-001/
│   │       ├── README.md
│   │       ├── REFERENCES.md
│   │       └── versioned EN and PT-BR fixture files
│   ├── ARCHITECTURE.md
│   ├── CYBER_GRC_ENGINEERING_MASTER_ROADMAP.md
│   ├── CYBER_GRC_ENGINEERING_MASTER_ROADMAP_P18_REVIEW.md
│   ├── PORTFOLIO_STANDARDS.md
│   └── PORTFOLIO_STANDARDS_P18_REVIEW.md
├── projects/
│   ├── ai-cyber-risk-governance/
│   ├── cyber-grc-risk-register/
│   ├── cybersecurity-research/
│   ├── grc-automation-lab/
│   │   └── dashboards/
│   │       └── vulnerability-management/
│   ├── sap-grc-sod-lab/
│   └── sap-security-lab/
├── src/       # Paths referenced by the root/project documentation
├── data/      # Demonstration data paths referenced by the documentation
├── tests/     # Test paths referenced by the documentation
└── README.md
```

Project-specific READMEs remain the primary source for each project's scope, prerequisites, execution instructions, limitations, and evidence. The main Master Roadmap is the baseline strategic reference. P18 review documents remain separate review artifacts until their changes are formally approved.

## 12. Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/adriana-cybergrc/cyber-grc-engineering-portfolio.git
   cd cyber-grc-engineering-portfolio
   ```

2. Read the relevant project README before installing dependencies or executing commands.
3. Review prerequisites, input schemas, configuration, and data-handling requirements.
4. Use synthetic or appropriately sanitized data.
5. Execute only the commands and tests documented for the selected project.
6. Record the environment, versions, inputs, outputs, test results, and limitations when reproducing an experiment.

The reviewed source package does not establish a complete root-level dependency manifest. Dependency installation instructions should therefore be taken from the relevant project documentation rather than assumed here.

## 13. Quality and validation

Where applicable, projects should progressively demonstrate:

- **Functional correctness:** behavior matches documented rules and acceptance criteria.
- **Input validation:** malformed, missing, duplicate, stale, or unexpected values are handled safely.
- **Test reproducibility:** scenarios can be repeated with known inputs and expected outcomes.
- **Data integrity:** records, exports, and persistent state retain the intended information.
- **Traceability:** significant changes and conclusions can be linked to their sources and owners.
- **Security and privacy:** access assumptions, data handling, and trust boundaries are explicit.
- **Transparency:** unsupported integrations, incomplete coverage, and unverified claims are clearly identified.

Test status must reflect tests that have actually been executed. A manually exercised prototype must not be described as comprehensively tested or production-ready.

## 14. Security, privacy, and responsible use

This is an independent educational, engineering, and research portfolio. It is not affiliated with or endorsed by NIST, ISO, ISACA, SAP, or any employer.

- Use synthetic or appropriately anonymized data in public demonstrations.
- Do not publish credentials, secrets, confidential architecture, personal data, supplier details, internal audit evidence, or exploitable production vulnerability information.
- Verify calculations, control mappings, assumptions, and applicable references before adapting artifacts to a real environment.
- Do not treat prototype outputs as definitive risk decisions or proof of compliance.
- Do not use AI outputs as a substitute for accountable review or authorized approval.
- Preserve evidence provenance, test results, and known limitations.
- Review changes and obtain the required authorization before repository integration or external publication.

---

**Governance that guides decisions. Engineering that makes controls actionable. Evidence that makes outcomes verifiable.**

[Explore the repository](https://github.com/adriana-cybergrc/cyber-grc-engineering-portfolio) · [Open VulnOps on GitHub Pages](https://adriana-cybergrc.github.io/cyber-grc-engineering-portfolio/projects/grc-automation-lab/dashboards/vulnerability-management/vulnerability_executive_dashboard.html) (expected route; HTTP not verified) · [View VulnOps source](https://github.com/adriana-cybergrc/cyber-grc-engineering-portfolio/blob/main/projects/grc-automation-lab/dashboards/vulnerability-management/vulnerability_executive_dashboard.html) · [View GRC Executive Dashboard source](https://github.com/adriana-cybergrc/cyber-grc-engineering-portfolio/blob/main/projects/grc-automation-lab/dashboards/grc-executive/grc_executive_dashboard.html)

*Cyber GRC Engineering Portfolio · Learn · Build · Validate · Improve*