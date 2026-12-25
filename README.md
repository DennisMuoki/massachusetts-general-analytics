# Massachusetts General Analytics

[![Portfolio Project](https://img.shields.io/badge/Portfolio-Healthcare%20Analytics-17365D?style=for-the-badge)](https://github.com/DennisMuoki)
[![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-742774?style=for-the-badge)](https://learn.microsoft.com/power-query/)
[![MySQL](https://img.shields.io/badge/MySQL-Relational%20Analysis-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboarding-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Analytical%20Measures-0078D4?style=for-the-badge)](https://learn.microsoft.com/dax/)

An end-to-end healthcare analytics project exploring patient encounters, medical procedures, payer coverage, claim costs, and potential 30-day return encounters through Excel, Power Query, MySQL, Power BI, and DAX.

> **Scope:** This repository uses only the information published in the source article. It documents the workflow, SQL patterns, model, dashboard design, and explicitly stated analytical considerations. It does not add unpublished patient-level records or transcribe image-only KPI values as new facts.

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools used](#tools-used)
- [Repository contents](#repository-contents)
- [Conclusion](#conclusion)
- [Source documentation](#source-documentation)

## Project overview

Healthcare organizations generate data through patient admissions, medical procedures, encounters, insurance coverage, and financial transactions. This project shows how those records can be prepared, related, analyzed, and presented for operational and financial review.

The workflow starts with Excel and Power Query, moves into MySQL for relational analysis, and finishes in Power BI with DAX measures and two interactive report pages:

- **Encounters Overview:** healthcare utilization, financial performance, and potential return encounters.
- **Procedures Overview:** medical procedure utilization and associated costs.

## Objectives

- Understand patient encounters, service classifications, and encounter duration.
- Examine medical procedure frequency and base costs.
- Analyze claim costs and payer coverage.
- Compare monthly unique patient counts.
- Investigate potential return encounters within 30 days.
- Build interactive Power BI reporting for operational and financial questions.

## Dataset

The project uses five related healthcare datasets:

| Dataset | Documented content |
|---|---|
| `patients` | Patient-level information |
| `encounters` | Healthcare visits, classifications, dates, and financial information |
| `procedures` | Medical procedures and base costs |
| `payers` | Insurance and healthcare payment organizations |
| `organizations` | Healthcare service provider information |

The source article does not publish the complete raw files or a row-level extract in the article itself. The repository therefore documents the fields, relationships, transformations, queries, and dashboard design rather than recreating patient records.

## Data cleaning

### Excel and Power Query preparation

The documented preparation process included:

1. Inspect column names and field descriptions.
2. Review patient and encounter identifiers.
3. Check date and time fields.
4. Review procedure, payer, and financial fields.
5. Standardize date and time formats.
6. Remove duplicate records at the correct record-grain level.
7. Validate data types and column names.
8. Review missing values and inconsistent values.
9. Export prepared datasets to CSV for MySQL import.

Dates were prepared for the MySQL `DATETIME` format `YYYY-MM-DD HH:MM:SS`. The process used appropriate date and time fields for `YEAR()`, `DATE_FORMAT()`, `DATEDIFF()`, and `TIMESTAMPDIFF()` analysis.

### MySQL validation

The MySQL database was named `project_db` and contained the five tables listed above. The documented validation included:

- `SHOW DATABASES` and `SHOW TABLES`.
- `SELECT` queries to inspect table records.
- `DESCRIBE` statements to review table structures.
- Record-count reconciliation across source files and database tables.
- Correction of imported encoding characters such as `ï»¿` in column names.
- Conversion of encounter `START` and `STOP` fields to `DATETIME`.
- Checks for missing stop times and missing payer values.
- Checks for unusual financial values, including negative total claim costs.

### Preparation screenshots

![Hospital analytics project overview](Images/01-project-overview.png)

![Excel preparation](Images/02-excel-preparation.png)

![Power Query preparation](Images/03-power-query.png)

![MySQL database](Images/04-mysql-database.png)

![Record validation](Images/05-record-validation.png)

![Data quality checks](Images/06-data-quality.png)

## Analysis

### Encounter operations

The documented SQL analysis covered:

- Encounter volumes by year.
- Monthly encounter patterns.
- Encounter classification volumes.
- Encounter duration grouped into 24 hours or less and over 24 hours.
- Counts of encounters with zero or missing payer coverage.

Encounter duration was calculated with `TIMESTAMPDIFF()` and grouped with a `CASE` expression. The source notes that encounter duration should not automatically be interpreted as inpatient length of stay because its meaning depends on encounter classification and source-system practices.

### Payer and financial analysis

The payer analysis used a `LEFT JOIN` between encounters and payers. It compared total encounter counts and average total claim costs by payer name.

The project also used `COALESCE(payer_coverage, 0)` to count records where payer coverage was zero or missing. The source distinguishes this combined analytical category from confirmed uninsured status.

### Medical procedures

Two procedure analyses were documented:

1. The ten most frequently recorded procedure codes, with descriptions, times performed, and average base cost.
2. The ten procedure codes with the highest average base cost, with descriptions, average base cost, and times performed.

These views separate procedure frequency from procedure cost. A high-cost procedure may be less frequent, while a lower-cost procedure may contribute more total activity because it occurs often.

### Patients and potential return encounters

Monthly unique patient analysis used `COUNT(DISTINCT patient)` to distinguish individual patients from total encounter counts.

Potential 30-day return encounters were investigated with a self-join on the encounters table. The documented conditions required the later encounter to belong to the same patient, begin after the earlier encounter ended, and occur within 30 calendar days.

The article describes this as a broad return-encounter measure rather than a clinically validated readmission rate. A formal readmission measure would require additional eligibility rules, discharge logic, and exclusions.

### SQL patterns documented in the project

| Analytical question | Main SQL technique |
|---|---|
| Encounters by period | `YEAR()`, `DATE_FORMAT()`, `GROUP BY` |
| Encounter duration | `TIMESTAMPDIFF()`, `CASE` |
| Payer enrichment | `LEFT JOIN`, `COALESCE()` |
| Procedure rankings | `COUNT()`, `AVG()`, `ORDER BY`, `LIMIT` |
| Monthly unique patients | `COUNT(DISTINCT patient)` |
| Potential 30-day returns | Self-join and `DATEDIFF()` |

### Analysis screenshots

![Encounter analysis](Images/07-encounter-analysis.png)

![Procedure analysis](Images/08-procedure-analysis.png)

![Payer analysis](Images/09-payer-analysis.png)

![Potential readmission analysis](Images/10-readmission-analysis.png)

## Pivot Tables

The article describes Excel and Power Query preparation, MySQL aggregation, and Power BI reporting. It does not publish standalone Excel PivotTable layouts. The documented grouped outputs are represented through SQL queries and Power BI visuals for:

- Encounters by year and classification.
- Payer coverage by year.
- Procedure frequency and base cost.
- Monthly unique patients.
- Potential 30-day return encounters.

The included Excel companion records these documented analytical views and workflow notes. It does not present itself as the original source workbook.

## Dashboard

### Encounters Overview

The first Power BI page combines operational, financial, and patient-return analysis. It includes KPI measures for:

- Total encounters.
- Unique patients.
- Total claim cost.
- Payer coverage percentage.
- Potential 30-day readmission events over time.

Supporting visuals cover encounter trends by year, encounter volume by classification, payer coverage by year, and potential return encounters over time. Slicers are provided for Year, Month, Encounter Classification, and Payer.

![Encounters Overview dashboard](Images/11-encounters-dashboard.png)

### Procedures Overview

The second Power BI page focuses on medical procedure utilization and costs. It includes measures for:

- Distinct procedures.
- Total procedures performed.
- Total procedure cost.
- Average procedure base cost.

The page includes procedure comparison charts, a time-based procedure visual, and payer coverage context.

![Procedures Overview dashboard](Images/12-procedures-dashboard.png)

### Dashboard model screenshots

![Power BI dashboard KPIs](Images/13-dashboard-kpis.png)

![Power BI dashboard filters](Images/14-dashboard-filters.png)

![Power BI dashboard detail](Images/15-dashboard-detail.png)

## Key insights

The article explicitly establishes these analytical considerations:

- Patient, encounter, and procedure records represent different levels of detail and should not be counted interchangeably.
- Encounter volumes and service classifications can support resource allocation, service capacity planning, staffing assessments, and scheduling decisions.
- Payer coverage and claim-cost analysis can help investigate coverage gaps, payer-level financial patterns, unusual claim values, and healthcare expenditure planning.
- Procedure frequency and base-cost analysis separates high-volume services from high-cost services.
- Monthly unique-patient counts provide a different view from total encounter counts.
- Potential 30-day return encounters can support investigation of repeat healthcare utilization and follow-up needs.
- Missing payer coverage should be distinguished from confirmed zero coverage where possible.
- Procedure base cost and total encounter claim cost are different financial measures.
- Return encounters within 30 days are not automatically unplanned inpatient readmissions.

The article’s image-based dashboard outputs are included in `Images/`. Numeric KPI values that are not explicitly transcribed in the article text are not reproduced as new claims in this README.

## Recommendations

The documented analysis supports these operational and financial areas for further review:

- Use encounter classifications and volumes to inform resource allocation, capacity planning, staffing, and scheduling.
- Monitor claim costs and payer coverage to investigate coverage gaps and unusual values.
- Review high-volume procedures for supply, staffing, capacity, and scheduling needs.
- Review high-cost procedures separately from high-frequency procedures.
- Compare monthly unique-patient counts with total encounters to distinguish patient reach from visit frequency.
- Use potential 30-day returns for follow-up investigation rather than treating them as a standalone clinical quality measure.
- Validate record counts, data grain, relationships, and KPI definitions before publishing healthcare results.
- Protect patient-level identifiers and personal information when sharing project files or screenshots.

## Tools used

| Tool | Role |
|---|---|
| Microsoft Excel | Initial data inspection, date formatting, and preparation |
| Power Query | Data transformation, validation, and duplicate removal |
| MySQL | Relational storage, validation, joins, aggregations, and SQL analysis |
| Power BI | Interactive visualizations and dashboard pages |
| DAX | KPI and analytical measures |

## Repository contents

```text
.
├── ATTRIBUTION.md
├── Images/
│   ├── 01-project-overview.png
│   ├── 02-excel-preparation.png
│   ├── 03-power-query.png
│   ├── 04-mysql-database.png
│   ├── 05-record-validation.png
│   ├── 06-data-quality.png
│   ├── 07-encounter-analysis.png
│   ├── 08-procedure-analysis.png
│   ├── 09-payer-analysis.png
│   ├── 10-readmission-analysis.png
│   ├── 11-encounters-dashboard.png
│   ├── 12-procedures-dashboard.png
│   ├── 13-dashboard-kpis.png
│   ├── 14-dashboard-filters.png
│   └── 15-dashboard-detail.png
├── Massachusetts_General_Analytics.xlsx
└── README.md
```

## Conclusion

Massachusetts General Analytics demonstrates an end-to-end healthcare workflow that connects Excel preparation, Power Query transformation, MySQL relational analysis, Power BI modeling, and DAX measures.

The project separates healthcare utilization, financial performance, procedure activity, payer coverage, and patient return-encounter questions. It also shows why healthcare reporting requires attention to data grain, missing values, relationships, definitions, and privacy.

## Source documentation

- [Beyond Patient Counts: Uncovering Hospital Operations and Procedure Costs with Excel, MySQL and Power BI](https://medium.com/@infolinkmuoki/beyond-patient-counts-uncovering-hospital-operations-and-procedure-costs-with-excel-mysql-and-83b6fefc22ed)
- [Attribution and image provenance](ATTRIBUTION.md)
