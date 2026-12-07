# Power BI report

## Report pages

| Page | What it shows |
|---|---|
| Summary | Total customers, new joiners, churn count and churn share. Breakdowns by demographics, payment, contract, tenure, geography, internet type, and service status. |
| Churn Reason | Tooltip with reason-level churn counts for the selected category. |

## Power Query

- `prod_Churn` adds a whole-number churn flag mapped from customer status and charge bands at 20, 50, and 100. The documented final label is `> 100`, although its rule includes exactly 100. Use `>= 100` if relabeling the band.
- `mapping_AgeGrp` references distinct ages and sorts four age bands using numeric keys.
- `mapping_TenureGrp` references distinct tenures and uses group labels to assign numeric keys in the order under 6, 6 to under 12, 12 to under 18, 18 to under 24, and at least 24 months. Compare the group-label column when recreating the sort, and keep the labels free of trailing spaces.
- `prod_Services` unpivots service columns into `Services` and `Status`. One customer can appear under multiple services, so use the main customer table for portfolio-wide counts.

## Dashboard measures

```dax
Total Customers = COUNT(prod_Churn[Customer_ID])
New Joiners =
    CALCULATE([Total Customers], prod_Churn[Customer_Status] = "Joined")
Total Churn = SUM(prod_Churn[Churn Status])
Churn Rate = DIVIDE([Total Churn], [Total Customers])
```

The dashboard uses all statuses in its unfiltered churn denominator. The notebook uses customers with known outcomes and applies its own segment banding and monthly-charge quality rules. KPI values from both approaches are documented in the project README.
