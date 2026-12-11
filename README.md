<div align="center">

# 🇮🇳 District-Level Economic Analytics
**SQL · Tableau · Business Intelligence**

**Portfolio owner & maintainer: [Shubham Tandale](https://github.com/tandaleshubham21)**

[![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-336791?style=flat-square)](SQL%20Queries/)
[![Tableau](https://img.shields.io/badge/Tableau-Visualization-E97627?style=flat-square&logo=tableau)](sectoral%20analysis_v2025.3.twbx)
[![CI](https://github.com/tandaleshubham21/Sector-wise-Analysis-for-Indian-States/actions/workflows/ci.yml/badge.svg)](https://github.com/tandaleshubham21/Sector-wise-Analysis-for-Indian-States/actions)
[![License](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square)](LICENSE)

[Project showcase](PROJECT_SHOWCASE.md) · [SQL queries](SQL%20Queries/) · [Tableau workbook](sectoral%20analysis_v2025.3.twbx)

</div>

## Business question
Where is economic activity concentrated, how does the sector mix differ between districts, and which regions warrant deeper investigation? This historical project compares primary, secondary and tertiary sector contributions and per-capita measures across Indian states and districts.

## Analytical capabilities

| Skill | Application |
| --- | --- |
| Advanced SQL | Aggregation, joins, subqueries and ranking |
| Window functions | RANK, LAG and cumulative measures |
| Time series | Comparing sector performance over 2007–2013 |
| Tableau | Maps, sector comparisons and income trends |
| GitHub Actions | Automated repository validation |

## Key findings
The original project analysis reports:
- Strong tertiary-sector activity in districts such as Thane, Pune and Nagpur.
- Higher primary-sector dependence in Osmanabad, Beed and Parbhani.
- Pune and Thane as major contributors in the Maharashtra comparison.
- Substantial differences in per-capita measures across districts.

These are historical observations rather than current forecasts. Constant-price and current-price figures should be interpreted separately.

## Explore the analysis

| Artifact | Purpose |
| --- | --- |
| [SQL Queries](SQL%20Queries/) | Analytical queries |
| [Main SQL script](project%20code.sql) | Core analysis |
| [Query outputs](Query%20Outputs/) | Saved results |
| [Tableau packaged workbook](sectoral%20analysis_v2025.3.twbx) | Interactive visualization |
| [Static dashboard](dashboards/static/index.html) | Browser-based dashboard file |
| [Project report](Reports/Sectorial%20Analysis%20Report.docx) | Detailed analysis |
| [Source modules](src/) | Supporting code |

Download the workbook and open it in a compatible Tableau version. Download the static HTML to explore it locally. Review the SQL dialect and required source tables before executing queries.

## Quality & reproducibility
The [GitHub Actions workflows](.github/workflows/) support automated repository validation and timestamp maintenance. Successful file validation does not independently establish the accuracy of economic findings.

**Last automated validation:** <!-- LAST_VALIDATED: -->**2026-12-11 08:34:23 UTC** <!-- /LAST_VALIDATED -->

Next: document source-data provenance and database setup, publish an accessible Tableau demo, and improve reproducibility.

---

**Maintained by Shubham Tandale** · [More analytics projects](https://github.com/tandaleshubham21) · [MIT License](LICENSE)
