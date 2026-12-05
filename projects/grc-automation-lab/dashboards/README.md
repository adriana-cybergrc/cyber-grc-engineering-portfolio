# Cyber GRC Engineering — Dashboards

This directory contains standalone reporting prototypes. Repository HTML files are source artifacts; they are not evidence that GitHub Pages is currently deployed.

## 1. Vulnerability Management — VulnOps

**Source:** `vulnerability-management/vulnerability_executive_dashboard.html`

[Open VulnOps on GitHub Pages](https://adriana-cybergrc.github.io/cyber-grc-engineering-portfolio/projects/grc-automation-lab/dashboards/vulnerability-management/vulnerability_executive_dashboard.html) (expected route; HTTP reachability not independently verified) · [View HTML source](https://github.com/adriana-cybergrc/cyber-grc-engineering-portfolio/blob/main/projects/grc-automation-lab/dashboards/vulnerability-management/vulnerability_executive_dashboard.html)

The browser prototype supports CSV import/export, filters, executive indicators, summaries, inventory search, and print. It uses fictional initial records and processes imported files locally.

See [Vulnerability Management README](vulnerability-management/README.md) for data contract, metric semantics, and limitations.

## 2. Executive GRC Dashboard

**Source:** `grc-executive/grc_executive_dashboard.html`

[Open Executive GRC on GitHub Pages](https://adriana-cybergrc.github.io/cyber-grc-engineering-portfolio/projects/grc-automation-lab/dashboards/grc-executive/grc_executive_dashboard.html) (expected route; HTTP reachability not independently verified) · [View HTML source](https://github.com/adriana-cybergrc/cyber-grc-engineering-portfolio/blob/main/projects/grc-automation-lab/dashboards/grc-executive/grc_executive_dashboard.html)

**Snapshot warning:** the current HTML embeds a historical Run 6 snapshot dated 2026-10-23. It is not live data and has not been reconciled to the later Run 9 context. Do not use its displayed counts as current management indicators.

## Publication status

GitHub Pages is enabled for this repository (`has_pages=true`). The latest visible Pages deployment completed successfully in workflow run `47465962739`, deploying `main` commit `66d6ceb8e8fbf60713769e947584489a2aace7ab`. The current review environment could not independently verify HTTP/browser reachability, and this maintenance branch has not been deployed. Keep the repository source links as fallback until the exact public routes pass a browser smoke test.

## Governance and security

- Use only synthetic or appropriately sanitized data.
- Do not upload production vulnerability exports, secrets, internal hostnames/IPs, personal data, supplier details, or confidential audit evidence.
- A record marked Fixed is not independently validated by VulnOps.
- Scanner severity is not equivalent to business risk.
- The prototypes do not replace source scanners, formal risk acceptance, or controlled remediation workflows.
- Review [Dashboard and Publication Review R0.1](../../../docs/DASHBOARD_PUBLICATION_REVIEW_R0.1.md) before claiming operational readiness.
