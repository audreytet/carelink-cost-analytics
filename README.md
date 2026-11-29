# CareLink Health Alliance — Cost & Utilization Analytics (Tableau)

A Tableau workbook for monitoring encounter costs, payer coverage and patient out-of-pocket spend across a hospital network.

**Tools:** Tableau · relationships data model · calculated fields
**Scope:** 27,891 encounters · 974 patients · 47,701 procedures · 10 payers · 2011–2022

---

## Business problem

CareLink aggregates encounter-level records across hospitals, clinics and payers. Leadership needed consolidated reporting on encounter volume, total and average cost, and how much of each claim payers cover versus patients, with trends over time to compare groups and spot high-cost outliers.

## The data model

Five tables related on their key IDs:

| Table | Grain |
|---|---|
| `encounters` | One encounter (fact): class, start and stop, claim cost, payer coverage |
| `patients` | One patient: demographics |
| `organizations` | One organisation |
| `payers` | One payer |
| `procedures` | One procedure, many per encounter |

The key modelling choice was to use **Tableau relationships instead of joins**, so the many-row procedures table does not fan out and double-count encounter costs.

## Measures

| Measure | Formula |
|---|---|
| Total encounters | `COUNT([Id])` |
| Encounters per patient | `COUNT([Id]) / COUNTD([Id (patients.csv)])` |
| Total claim cost | `SUM([TOTAL_CLAIM_COST])` |
| Average cost per encounter | Total claim cost ÷ total encounters |
| Total payer coverage | `SUM([PAYER_COVERAGE])` |
| Out-of-pocket cost | Total claim cost − total payer coverage |
| Payer coverage ratio % | Payer coverage ÷ total claim cost |
| Out-of-pocket ratio % | Out-of-pocket cost ÷ total claim cost |

The workbook has 18 worksheets built on these measures, including monthly claim cost trend, cost and encounter volume trend, total cost by encounter class, claim cost by gender and race, and the coverage and out-of-pocket ratios.

## Headline numbers

Computed with the workbook's measures on the full dataset:

- **$101.5M** total claim cost across 27,891 encounters, an average of **$3,640 per encounter**.
- Payers cover only **30.6%** of claim cost, leaving **69.4%** as patient out-of-pocket.
- Ambulatory encounters make up 45% of volume and 35.7% of cost; urgent care is 13% of volume but 23.0% of cost.

---

## What's in this repository

```
carelink-cost-analytics/
├── workbook/   # CareLink_Cost_Analytics.twb (Tableau Desktop)
└── data/       # encounters, patients, organizations, payers, procedures (CSV)
```

To open the workbook, open `workbook/CareLink_Cost_Analytics.twb` in Tableau Desktop. If Tableau asks where the data is, point it to the CSV files in `data/`.

---

<sub>Case study from the 10Alytics Health Tech Analytics program. The records are synthetic patient data; CareLink Health Alliance is the case study's client. Workbook and analysis are my own work. More projects: [audreytet.github.io](https://audreytet.github.io)</sub>
