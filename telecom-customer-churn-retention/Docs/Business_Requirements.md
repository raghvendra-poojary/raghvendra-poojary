# Business requirements

The telecom retention team needs a consistent churn measure, a way to explore cancellation patterns, and a way to estimate outreach workload.

| Requirement | Acceptance criterion |
| --- | --- |
| Reconcile the staging import and production export | Compare the 32 source fields after applying documented null mappings |
| Report churn and explain denominator choices | Reproduce the Power BI snapshot and the Python known-outcome cohort |
| Support segment and cancellation-reason investigation | Provide a Summary page and Churn Reason tooltip |
| Evaluate outreach thresholds | Report holdout recall, precision, and queue size at the selected threshold |
