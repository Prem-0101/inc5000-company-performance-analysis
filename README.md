# 2014 Inc. 5000 – Business Performance Insights

An end-to-end data analytics portfolio project using **Excel, Oracle SQL, and Power BI** to explore the 2014 Inc. 5000 company-list dataset.

> **Dataset note:** This project analyses a historical 2014 dataset. It is an educational analysis of the records supplied with the project, not a current ranking of U.S. companies.

## Power BI Dashboard Preview

![Inc5000 Dashboard](Inc5000_Dashboard.png.png)

## Project overview

The project examines company revenue, reported growth, workforce size, industry distribution, and geographic patterns across 5,000 company records.

## Objectives

- Summarize company records and workforce totals.
- Compare total revenue across industries and states.
- Identify the highest-revenue companies.
- Compare average reported growth across industries.
- Examine where companies are concentrated geographically.
- Present the findings in an interactive Power BI report.

## Tools used

- **Microsoft Excel:** dataset inspection, removal of non-business metadata fields, missing-value review, Pivot Tables, and initial analysis.
- **Oracle SQL (10g):** aggregation, filtering, subqueries, `CASE` expressions, ranking functions, and window-function analysis.
- **Microsoft Power BI:** DAX measures, KPI cards, bar charts, and interactive Industry and State slicers.

## Dataset

The working dataset contains **5,000 company records** and these 13 business fields:

`ID`, `RANK`, `WORKERS`, `COMPANY`, `URL`, `STATE_L`, `STATE_S`, `CITY`, `METRO`, `GROWTH`, `REVENUE`, `INDUSTRY`, `YRS_ON_LIST`.

During preparation, six non-business metadata columns were excluded from the analysis copy. Blank `METRO` entries were assigned `Unknown` in the prepared copy; company records were retained.

**Data provenance and reuse:** Add the original dataset download/source URL and confirm its redistribution terms before publishing the raw CSV in this repository. Do not upload a dataset unless you are permitted to redistribute it.

## Workflow

1. **Excel preparation:** inspect the fields, remove irrelevant metadata from the working copy, review missing values, and build Pivot Tables.
2. **SQL analysis:** load the prepared data into the Oracle table `INC5000_COMPANIES` and query company counts, revenue totals, state/industry summaries, rankings, growth, and revenue contribution.
3. **Power BI reporting:** import the prepared data, create DAX measures, build KPI cards and analytical charts, and add Industry and State slicers.

## Dashboard measures

The report includes these measures:

- Total Companies
- Total Workers
- Average Growth
- Total Revenue

The report also includes views for:

- Top 10 Industries by Revenue
- Top 10 Companies by Revenue
- Top 10 States by Revenue
- Average Revenue Growth by Industry
- Top 10 States by Company Count

## Selected findings from the analysis

The following are findings from the working dataset and the report built for this project:

- **Health** has the highest total revenue among the industries shown in the industry summary.
- **California** has the highest total revenue among the states in the state summary.
- **California** has the largest company count in the state-level company distribution.
- **Human Resources** has the largest total workforce among the industries in the workforce summary.

Revenue units and the meaning/scale of the `GROWTH` field should be interpreted according to the original dataset documentation. Confirm those definitions before presenting financial figures as currency or describing growth as a conventional percentage.

## Repository structure

A suggested structure for this repository is:

```text
inc5000-company-performance-analysis/
├── README.md
├── excel/
│   └── cleaning-and-analysis-notes.md
├── sql/
│   ├── 01_industry_company_count.sql
│   ├── 02_industry_revenue.sql
│   ├── 03_top_companies_by_revenue.sql
│   ├── 04_state_revenue_and_company_count.sql
│   └── additional-analysis.sql
├── powerbi/
│   └── Inc5000_Company_Analysis.pbix   # optional; include only if suitable to share
├── screenshots/
│   └── dashboard-overview.png
└── data/
    └── README.md                      # source, attribution, and access instructions
```

Keep the original source file unchanged. If the dataset's terms do not allow redistribution, keep the CSV out of the public repository and document how an authorized reader can obtain it.

## How to view the project

1. Review the dashboard screenshot in `screenshots/`.
2. Open the SQL scripts in `sql/` to review the analysis queries.
3. If the Power BI file is included, open it with Power BI Desktop and use the Industry and State slicers to explore the report.
4. Obtain the dataset from its authorized source, following the attribution and reuse terms recorded in `data/README.md`.

## Limitations

- This is a historical, cross-sectional analysis of the 2014 list, not a live company-performance tracker.
- Results depend on the completeness, definitions, and units in the supplied dataset.
- Revenue and growth definitions should be checked against the original dataset documentation before making external business or investment conclusions.

## Author

**Premkumar M**  
Aspiring Data Analyst | 2026 Graduate  

Add your LinkedIn and GitHub profile links here before publishing.
