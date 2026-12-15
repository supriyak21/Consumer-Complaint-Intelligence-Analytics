# Consumer Complaint Intelligence Analytics

![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-FF6F00?style=for-the-badge&logo=google-cloud&logoColor=white)

Analyzed 3.45M+ CFPB consumer complaints using BigQuery SQL to identify financial institutions with elevated regulatory risk. Developed a multi-dimensional risk scoring framework and an interactive Looker Studio dashboard to support risk monitoring and compliance prioritization.

## Dataset

- **Source:** CFPB Consumer Complaint Database
- **Records:** 3.45M+
- **Companies analyzed:** 1,016
- **Trend coverage:** December 2011 – August 2022
- **Key fields:** Company, Product, State, Date Received, Timely Response, Consumer Disputed

## Data Sources

- **BigQuery:** Data storage, SQL analysis, and risk scoring.
- **Google Sheets:** https://docs.google.com/spreadsheets/d/1UOkutw_uzShPTMVTYxu_jtijsJbYo2pOvS7o-RLp9pY/edit?usp=sharing

  
## Dashboard Preview

### Executive Summary

![Executive Summary](executive_summary.png)

### Company Risk Drilldown

![Company Risk Drilldown](company_risk_drilldown.png)

### Complaint Trends Analysis

![Complaint Trends Analysis](complaint_trend_analysis.png)

**[View Interactive Looker Studio Dashboard](https://datastudio.google.com/s/ut_nbkxWIJU)**

## Key Features

- Company-level risk assessment using four complaint risk indicators.
- Composite risk scoring and HIGH, MEDIUM, and LOW classification.
- Executive KPI monitoring and state-level complaint analysis.
- Company-level risk comparison and drilldown.
- Monthly complaint trends and product-level analysis.
- Interactive filtering by risk level and financial product.

## Risk Scoring

Built a composite risk score using four dimensions:

| Risk Indicator | Scoring Criteria |
|---|---|
| Complaint Volume | Based on company complaint volume |
| Dispute Rate | Based on consumer dispute percentage |
| Response Failure Rate | Based on untimely responses |
| Complaint Growth | Based on 2014–2016 complaint growth |

Each indicator contributes 1–3 points.

| Risk Classification | Composite Score |
|---|---:|
| HIGH | 10–12 |
| MEDIUM | 7–9 |
| LOW | 4–6 |

## Key Findings

- **1,016** financial institutions analyzed.
- **2** institutions classified as HIGH risk.
- **267** institutions classified as MEDIUM risk.
- **73.5%** of institutions classified as LOW risk.
- Credit reporting represents the largest complaint category.
- Identified institutions with elevated complaint growth and response failure rates.
