# Output Data Dictionary

All files are UTF-8 CSV with headers, comma delimiter, dot decimal separator, and ISO dates. Percentage columns use 0–100 units; blank ratios mean undefined. Price/revenue display columns are serialized with six decimal places. Exact additive reconciliation uses integer millionths (`*_microunits`). Currency is not independently confirmed.

## sales_transactions.csv

Role: **generated output of notebook 02 and input to notebook 03**. Notebook 01 validates raw sources first; notebook 02 performs the product join. Notebook 03 reads this CSV and never overwrites it.

Grain: **one order item**, identified uniquely by `order_item_id`. All source items and order statuses are retained. No customer contact, location, or demographic fields are exported.

| Column | Type / meaning | Aggregation rule |
| --- | --- | --- |
| order_item_id | Integer; source order_items.id | Unique item key, not an order count |
| order_id | Integer; parent order | DISTINCTCOUNT for orders |
| product_id | Integer; source product | Key; source products are unique |
| order_status | Text; orders.status | Governs completed-sales metrics |
| item_status | Text; order_items.status | Audit field; all match order status in this snapshot |
| order_created_at_utc | ISO UTC text to whole seconds: YYYY-MM-DDTHH:MM:SSZ | Fractional seconds truncated, not rounded; raw source preserved. Order creation, repeated per item; not payment |
| order_month | Date YYYY-MM-01 | UTC order creation month |
| category | Text; products.category | Category dimension; supplied labels preserved |
| sale_price | Decimal, six places | Sum only under intended status scope |
| sale_price_microunits | Integer millionths | Exact additive sale price; divide by 1,000,000 |
| completed_revenue | Decimal; price for Complete, otherwise 0 | Additive completed-sales proxy |
| completed_revenue_microunits | Integer millionths; Complete only | Preferred exact additive revenue measure |

## monthly_sales.csv

Grain: **one continuous calendar month**, unique `order_month`. Counts are independently calculated at order grain, revenue at item grain.

| Column | Type / meaning | Aggregation rule |
| --- | --- | --- |
| order_month | Date YYYY-MM-01 | Unique month key |
| revenue_microunits | Integer millionths; completed revenue | Additive across months |
| completed_orders | Integer; distinct Complete orders | Additive across creation months |
| total_orders | Integer; distinct all-status orders | Additive across creation months |
| revenue | Decimal; revenue_microunits / 1,000,000 | Additive, source currency units |
| aov | Decimal; revenue / completed_orders | Do not sum or average without weights |
| completion_rate_pct | Decimal 0–100 | Recalculate from completed/total orders |
| mom_revenue_growth_pct | Decimal %; raw calendar MoM | First/zero-prior month blank; do not aggregate |
| is_partial_period | Integer 0/1 | Boundary calendar dates do not cover full month |
| mom_comparable | Integer 0/1 | Both months nonpartial, both have orders, previous revenue nonzero |

Missing calendar months are zero-filled for counts/revenue rather than skipped. AOV is blank with zero completed orders. Raw MoM is still exported for boundary periods, with comparability flagged separately.

## category_performance.csv

Grain: **one category** over the entire observed period, Complete orders only.

| Column | Type / meaning | Aggregation rule |
| --- | --- | --- |
| category | Text, unique category label | Group key |
| revenue_microunits | Integer millionths | Additive across categories |
| completed_orders | Integer; distinct completed orders touching category | NOT additive across categories |
| completed_items | Integer; number of completed item rows | Additive across categories |
| revenue | Decimal; completed revenue | Additive across categories |
| revenue_share_pct | Decimal 0–100; share of all completed revenue | Shares sum to 100 for this complete category set |

## order_status.csv

Grain: **one status** at the dataset snapshot, all orders counted from `orders`.

| Column | Type / meaning | Aggregation rule |
| --- | --- | --- |
| order_status | Text, unique status | Group key |
| total_orders | Integer; distinct orders in status | Additive over statuses |
| order_share_pct | Decimal 0–100 | Share of all orders; sums to 100 |

## Stage reports

| File | Owner | Contents |
| --- | --- | --- |
| validation_report.json | Notebook 01 | Initial checks, nonzero findings, skipped checks (null means not assessed), passed/needs_review status, source hashes, raw date range, status counts, unused metadata gaps |
| transformation_report.json | Notebook 02 | Initial-report hash, audited cleaning actions, post-cleaning checks/skips, in_progress/needs_review/passed status; on success also prepared CSV hash/row count, impact and precision rules |
| analysis_report.json | Notebook 03 | Prepared input hash, preparation-report hash, metric/CSV checks, business totals and summary-output row counts |

No report contains credentials or requires a database. Notebook 02 accepts passed or needs_review initial reports for matching sources, then blocks transformation/export until post-cleaning checks pass. Notebook 03 accepts only a passed preparation report and matching input hashes. Reports are generated output, not code the learner needs to maintain separately.


## Folder context

This dictionary describes Sales Performance outputs in `../outputs/` relative to this guide. Raw source CSVs are shared at `../../../dataset/`. Notebook references 01-03 belong to `../notebooks/` within Sales Performance; Customer Retention has its own separate notebooks and dictionary.
