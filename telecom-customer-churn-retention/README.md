<div align="center">

# Telecom Customer Churn & Retention Analysis

### From customer records to a targeted retention pilot

![SQL Server](https://img.shields.io/badge/SQL_Server-Data_Pipeline-CC2927?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-Churn_Reporting-F2C811?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-Statistical_Analysis-3776AB?style=for-the-badge)

**SQL Server ETL → Power BI reporting → Python analysis → Retention pilot design**

[View Preview](#churn-preview) · [Explore Findings](#key-analytical-findings) · [Reproduce Analysis](#how-to-inspect-and-reproduce)

</div>

## Executive snapshot

| **6,418** | **1,732** | **26.99%** | **81.6%** |
| :---: | :---: | :---: | :---: |
| Customers analyzed | Recorded cancellations | Snapshot churn rate | Historical holdout recall |

## Business problem

A telecom retention team needs to know which customers are leaving, which segments warrant investigation, and whom to contact first in a retention pilot. This portfolio case study follows 6,418 customer records from SQL Server staging through Power BI reporting and Python analysis.

## Churn preview

![Power BI churn dashboard Summary page](Assets/dashboard_overview.webp)

The Summary page shows 27.0% after rounding the 26.99% snapshot churn rate to one decimal place. The [Power BI notes](Power%20BI/README.md) describe the Summary page, Churn Reason tooltip and DAX measures.

## Key analytical findings

| Question | Finding |
|---|---|
| How much churn was recorded? | 1,732 of 6,418 customers, or **26.99%** in the dashboard snapshot. |
| What share churned among customers with a known outcome? | 1,732 of 6,007 customers, or **28.83%**, after excluding 411 new joiners. |
| Where was churn concentrated? | Month-to-month customers represented **88.28%** of recorded cancellations. Historical churn share reached **52.38%** for this contract type. |
| How well did the outreach threshold work on historical data? | Logistic regression identified **283 of 347** churners (**81.6% recall**, **61.5% precision**) while flagging **460 of 1,202** holdout records (**38.3%**). |

## Approach and tools

1. **SQL Server.** Imported the CSV into `dbo.stg_Churn` with the Import Wizard. Profiled distinct values and nulls, then applied field-specific replacements and wrote the production table with `SELECT INTO`. The staged input and production export reconcile across all 32 fields after these replacements.
2. **Power BI.** Added a numeric churn flag and monthly charge bands in Power Query, referenced age and tenure lookup tables for ordering, and unpivoted service fields. The Summary page covers KPIs, demographics, contracts, billing, geography, services and churn categories. The Churn Reason page supplies a report tooltip.
3. **Python.** Profiled the production export, treated 107 negative monthly charges as unverified, compared customer segments and tested the association between contract and churn. Compared logistic regression, decision tree and random forest against a dummy baseline. Chose the outreach threshold using training folds and evaluated it on a held-out sample.
4. **Retention proposal.** Test early outreach with month-to-month customers and separately investigate competitor offers and fiber service experience. Run a randomized pilot and measure incremental retention and contact cost.

## Evidence and proposed action

| Evidence | Proposed action | How to measure it |
| --- | --- | --- |
| Cancellations are concentrated among month-to-month customers | Randomize eligible customers between outreach and usual service | Incremental retention and contact cost |
| The model flags 38.3% of holdout records at the selected threshold | Evaluate the threshold at the team's actual outreach capacity | Queue size, recall, and precision |
| Cancellation reasons suggest service and competitor questions | Compare stated reasons with operational records | Verified reasons and customer outcomes after intervention |

## Project structure

| Folder | What you’ll find |
| --- | --- |
| [Assets](Assets) | Cropped Power BI Summary dashboard screenshot |
| [Data](Data) | Input files and placement instructions |
| [Docs](Docs) | Business requirements and findings |
| [Power BI](Power%20BI) | Report pages, transformations, and measures |
| [Python](Python) | Churn analysis and model evaluation notebook |
| [SQL](SQL) | Staging checks and production load scripts |

## How to inspect and reproduce

- [SQL scripts](SQL) cover distinct values, null profiling and the production load. Create the `db_Churn` database, import the authorized source CSV into `dbo.stg_Churn`, then run the numbered scripts. The final script creates a new table and requires `dbo.prod_Churn` to be absent.
- [Power BI notes](Power%20BI/README.md) document the report pages, transformations and KPI logic.
- [Jupyter notebook](Python/Telecom_Churn_Analysis.ipynb) contains the analysis and model evaluation. Install [dependencies](requirements.txt), place an authorized `prod_Churn.xlsx` (sheet `prod_Churn`) beside the notebook, then run all cells from that directory. The notebook writes the ranked CSV locally.

The public case study contains aggregate findings and analysis code. The customer CSV, production workbook, PBIX with embedded data and ranked output are for authorized local use.

The model was evaluated on historical records. Joiners have no observed future outcomes in the supplied snapshot, so their scores and billing figures illustrate pilot sizing. No retention lift or loss avoided was measured.


## Connect with me

**Raghvendra Poojary** · [LinkedIn](https://www.linkedin.com/in/raghvendra-poojaryy/) · [GitHub](https://github.com/raghvendra-poojary) · [Email](mailto:raghu.poojary1102@gmail.com)
