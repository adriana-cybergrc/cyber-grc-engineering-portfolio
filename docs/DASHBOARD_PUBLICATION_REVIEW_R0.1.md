# Dashboard and Publication Review — R0.1

**Status:** Review findings and remediation criteria; not a release certification.  
**Branch:** `maintenance/risk-matrix-dashboard-review`

## 1. Scope reviewed

- Vulnerability Management (VulnOps) standalone HTML and its README.
- Executive GRC Dashboard standalone HTML.
- Dashboard directory index and GRC Automation Lab README.
- Root README dashboard references.
- GitHub Pages URL reachability using the available external page inspection.

## 2. Findings

| ID | Severity | Finding | Evidence | Required correction / acceptance criterion |
|---|---|---|---|---|
| DB-001 | High | Executive GRC HTML is a static snapshot from Run 6 (2026-10-23), not a live dashboard. | HTML embeds fixed KPI values, fixed historical rows, and the Run 6 timestamp. | Clearly label it as a dated historical snapshot until a reproducible export pipeline is wired and the snapshot is regenerated from a verified execution. |
| DB-002 | High | A later lab context references Run 9 (2026-10-27), but no matching export was verified in the repository during this review. | Existing dashboard still presents Run 6. | Do not replace metrics with remembered values. Obtain and reconcile Run 9 source outputs before updating KPI values. |
| DB-003 | High | GitHub Pages deployment is enabled and the latest recorded deployment succeeded, but public HTTP reachability remains unverified. | Repository metadata reports `has_pages=true`. Pages workflow run `47465962739` completed successfully, including `build`, `deploy`, and `report-build-status`; deployed source commit was `66d6ceb8e8fbf60713769e947584489a2aace7ab` (`main`). External inspection could not open the expected site/dashboard URLs; the execution environment also could not resolve the domain. | Preserve source links as fallback. Validate the exact public URLs with a normal browser/HTTP client and confirm the deployed artifact. Do not infer a Pages outage from an inaccessible inspection result, and do not claim the portal is repaired yet. |
| DB-004 | Medium | Dashboard index contains malformed duplicated Markdown in the Executive GRC section. | `**Path:**### 2. Executive GRC Dashboard` and a GitHub source URL presented as an access link. | Correct heading/path syntax and distinguish source HTML from deployed site. |
| DB-005 | Medium | Root and project documentation describe the Pages dashboards as live/published without a current deployment check. | Existing README links and publication statements. | Use conditional/unverified deployment language until a successful smoke test is recorded. |
| DB-006 | Medium | VulnOps KPI labels require careful semantics: records marked Fixed are not independently validated, and SLA compliance only uses open records with defined deadlines. | HTML footnotes and client-side calculation logic. | Preserve these caveats adjacent to the KPIs and document missing-deadline denominator behavior. |
| DB-007 | Medium | CSV normalization can map unknown status/severity values into defaults, which can distort reporting if source values are unexpected. | Browser-side normalization functions. | Add an import validation/exception summary before operational use; do not silently treat unknown status as Open or unknown severity as Medium. |

## 3. Dashboard-specific review

### Vulnerability Management — VulnOps

Current implementation is a standalone HTML/JavaScript prototype. It loads fictional demonstration rows or a user-selected CSV, processes records locally in the browser, and offers filtering, indicators, summaries, search, export, and print.

Known boundaries:
- No direct Tenable or other scanner API integration.
- No scheduled ingestion or canonical vulnerability database.
- No durable centralized remediation workflow or tamper-resistant audit history.
- A record marked Fixed is not independently verified.
- SLA metrics depend on valid due dates and source-field mapping.
- Scanner severity is not equivalent to business risk.

Review criteria before operational use:
1. Validate mandatory identifiers, severity/status enumerations, date formats, and duplicate handling.
2. Display import row counts: accepted, rejected, normalized, and duplicate.
3. Display source file name, import timestamp, and declared data-as-of timestamp.
4. Make KPI denominators explicit, especially items without due dates.
5. Test empty files, malformed rows, quoted delimiters, localized dates, duplicate IDs, and unknown enumerations.
6. Confirm export preserves the filtered records and does not imply verified remediation.

### Executive GRC Dashboard

The current HTML is a static report. It must not be represented as live or current until a repeatable data-generation process is verified.

Review criteria:
1. Identify execution ID, execution timestamp, data-as-of time, and source artifact/version.
2. Reconcile all KPIs with the underlying run output and CSV inputs.
3. Reconcile severity totals with total findings.
4. Reconcile evidence issues, overdue tasks, maximum overdue days, and remediation validation counts with their authoritative source records.
5. Ensure the historical comparison does not mix runs or use inconsistent date/time zones.
6. Distinguish remediation recorded, remediation submitted, and remediation independently validated.
7. Keep unavailable metrics as N/A rather than inventing zero values.

## 4. GitHub Pages publication verification

Repository metadata confirms GitHub Pages is enabled (`has_pages=true`). The latest visible Pages workflow run before this review is `47465962739`, completed successfully on `main` at `2026-12-05T02:11:35Z`. Its build and deploy jobs both succeeded. The source commit associated with that deployment was `66d6ceb8e8fbf60713769e947584489a2aace7ab`. This confirms a successful deployment event, but not that the current public route responds correctly or that the new review branch is deployed. Before claiming a working portal, record:
- Pages source (GitHub Actions or branch/folder).
- Workflow/build run ID and conclusion, if Actions-based.
- Commit SHA deployed.
- Expected site base URL and case-sensitive relative paths.
- HTTP status and browser smoke-test result for both dashboards.
- Whether the deployed artifact matches the reviewed branch commit.

External page inspection could not access either the site root or the expected dashboard URLs. A direct request from the execution container also failed at DNS resolution, so this environment could not perform an HTTP status check. The successful Pages workflow means it is inaccurate to state that deployment itself is failing. The remaining issue is public route/HTTP/browser verification; its root cause remains **unconfirmed**.

## 5. Release gate

Do not merge or announce the dashboards as repaired until:
- Markdown links and relative source paths are validated.
- HTML/JavaScript syntax checks pass.
- CSV import and KPI calculation test cases pass.
- Executive snapshot values are reconciled to a specific execution.
- GitHub Pages deployment succeeds and both public URLs pass a browser smoke test. The current successful deployment is for `main` commit `66d6ceb8e8fbf60713769e947584489a2aace7ab`; the maintenance branch has not been deployed.
- The final diff is reviewed and approved.

No application test or Pages deployment test is claimed as executed by this document.
