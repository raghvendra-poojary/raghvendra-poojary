# Telecom Customer Churn & Retention Analysis

A telecom retention team needs to know which customers are leaving, which segments warrant investigation, and whom to contact first in a retention pilot. This portfolio case study follows 6,418 customer records from SQL Server staging through Power BI reporting and Python analysis.

## Results

| Question | Finding |
|---|---|
| How much churn was recorded? | 1,732 of 6,418 customers, or **26.99%** in the dashboard snapshot. |
| What share churned among customers with a known outcome? | 1,732 of 6,007 customers, or **28.83%**, after excluding 411 new joiners. |
| Where was churn concentrated? | Month-to-month customers represented **88.28%** of recorded cancellations. Historical churn share reached **52.38%** for this contract type. |
| How well did the outreach threshold work on historical data? | Logistic regression identified **283 of 347** churners (**81.6% recall**, **61.5% precision**) while flagging **460 of 1,202** holdout records (**38.3%**). |
| What would a pilot target? | The exploratory scoring exercise flagged **251 of 411** joiners, representing **12,941.45** in monthly billing, including estimates for missing charges. |

## Workflow

1. **SQL Server.** Imported the CSV into `dbo.stg_Churn` with the Import Wizard. Profiled distinct values and nulls, then applied field-specific replacements and wrote the production table with `SELECT INTO`. The staged input and production export reconcile across all 32 fields after these replacements.
2. **Power BI.** Added a numeric churn flag and monthly charge bands in Power Query, referenced age and tenure lookup tables for ordering, and unpivoted service fields. The Summary page covers KPIs, demographics, contracts, billing, geography, services and churn categories. The Churn Reason page supplies a report tooltip.
3. **Python.** Profiled the production export, treated 107 negative monthly charges as unverified, compared customer segments and tested the association between contract and churn. Compared logistic regression, decision tree and random forest against a dummy baseline. Chose the outreach threshold using training folds and evaluated it on a held-out sample.
4. **Retention proposal.** Test early outreach with month-to-month customers and separately investigate competitor offers and fiber service experience. Run a randomized pilot and measure incremental retention and contact cost.

## How to inspect and reproduce

- [SQL scripts](sql) cover distinct values, null profiling and the production load. Create the `db_Churn` database, import the authorized source CSV into `dbo.stg_Churn`, then run the numbered scripts. The final script creates a new table and requires `dbo.prod_Churn` to be absent.
- [Power BI notes](power-bi/README.md) document the report pages, transformations and KPI logic.
- [Jupyter notebook](notebooks/Telecom_Churn_Analysis.ipynb) contains the analysis and model evaluation. Install [dependencies](requirements.txt), place an authorized `prod_Churn.xlsx` (sheet `prod_Churn`) beside the notebook, then run all cells from that directory. The notebook writes the ranked CSV locally.

The public case study contains aggregate findings and analysis code. The customer CSV, production workbook, PBIX with embedded data and ranked output are for authorized local use.

The model was evaluated on historical records. Joiners have no observed future outcomes in the supplied snapshot, so their scores and billing figures illustrate pilot sizing. No retention lift or loss avoided was measured. Billing exposure is expressed in source units because the supplied fields do not specify a currency.
