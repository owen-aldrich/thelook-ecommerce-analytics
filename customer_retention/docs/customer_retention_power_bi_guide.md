# Customer Retention — Power BI Dashboard Guide

## Objective and handoff

Build the stakeholder dashboard in Power BI Desktop after running notebooks **01 → 02 → 03**.
The supplied Power BI Desktop report is included at [CustomerRetention_2Pages.pbix](../dashboard/CustomerRetention_2Pages.pbix). Python performs the analysis; Power BI presents its verified results.
Raw data stays in `../../../dataset/`. Import only these files from `../outputs/`:

| File / suggested table | Grain | Purpose |
|---|---|---|
| customer_summary.csv / Customers | One customer with at least one Complete order | Main KPI cards, repeat, interval and factor analysis |
| completed_orders.csv / CompletedOrders | One Complete order | Order drill-through and purchase history |
| cohort_retention.csv / CohortRetention | One cohort × age in calendar months | Cohort matrix with explicit unobserved cells |

Do not import the JSON reports as fact tables. Factor tables are derived from Customers, so additional factor CSVs are unnecessary.

## Model and data types

- Relationship: `Customers[user_id]` **1 → many** `CompletedOrders[user_id]`, single direction from Customers.
- **CohortRetention is disconnected.** Do not join cohort aggregates to the order fact or customer table.
- Set IDs, flags, order counts, cohort index, active/cohort counts and microunits to Whole number. `second_order_id` is nullable.
- Set money/durations to Decimal number. Money units follow the source; do not assume a currency symbol.
- Treat first_purchase_month, order_month, and cohort_month as Date; use the actual month-start column, not an automatic date hierarchy.
- Parse timestamp columns as Date/Time/Timezone in Power Query and preserve UTC. Naive desktop display must still be labelled UTC.
- Empty second_purchase_at/days_to_second_purchase is normal for one-time customers. Future cohort cells are blank, not zero.
- Keep first_cohort_year as Text. Use separate explicit category sort columns if needed for Q1–Q4 and delivery bands.
- Stored `retention_pct` is 0–100. The DAX ratios below return 0–1 and use Percentage formatting.
- For factors, only eligible rows enter the denominator. All customer features are based on the first observed Complete order.

## Measures

```dax
Total Customers = COUNTROWS(Customers)

Repeat Customers = SUM(Customers[is_repeat])

One-time Customers = [Total Customers] - [Repeat Customers]

Repeat Purchase Rate = DIVIDE([Repeat Customers], [Total Customers])

Average Days to Second Purchase = AVERAGE(Customers[days_to_second_purchase])

Median Days to Second Purchase = MEDIAN(Customers[days_to_second_purchase])

Eligible Customers 90d =
    CALCULATE(COUNTROWS(Customers), KEEPFILTERS(Customers[eligible_90d] = 1))

Repeat Customers 90d =
    CALCULATE(SUM(Customers[repeat_90d]), KEEPFILTERS(Customers[eligible_90d] = 1))

Repeat Purchase Rate 90d =
    DIVIDE([Repeat Customers 90d], [Eligible Customers 90d])

Delivery Eligible Customers 90d =
    CALCULATE(COUNTROWS(Customers), KEEPFILTERS(Customers[delivery_eligible_90d] = 1))

Repeat After Delivery 90d =
    CALCULATE(SUM(Customers[repeat_after_delivery_90d]),
              KEEPFILTERS(Customers[delivery_eligible_90d] = 1))

Delivery Repeat Rate 90d =
    DIVIDE([Repeat After Delivery 90d], [Delivery Eligible Customers 90d])

Cohort Cell Retention =
    IF(
        HASONEVALUE(CohortRetention[cohort_month]) &&
        HASONEVALUE(CohortRetention[cohort_index]) &&
        MAX(CohortRetention[is_observed]) = 1,
        DIVIDE(SUM(CohortRetention[active_customers]),
               MAX(CohortRetention[cohort_customers])),
        BLANK()
    )

Cohort Month Size =
    IF(HASONEVALUE(CohortRetention[cohort_month]),
       MAX(CohortRetention[cohort_customers]), BLANK())

Pooled Retention at Age =
    IF(
        HASONEVALUE(CohortRetention[cohort_index]),
        DIVIDE(
            CALCULATE(SUM(CohortRetention[active_customers]),
                      KEEPFILTERS(CohortRetention[is_observed] = 1)),
            CALCULATE(SUM(CohortRetention[cohort_customers]),
                      KEEPFILTERS(CohortRetention[is_observed] = 1))
        ),
        BLANK()
    )
```

Never average group percentages to get an overall rate. For pooled cohort retention, the age context must contain exactly one index, so every cohort contributes its denominator once. Eligible cohorts change across ages; show sample sizes.
Do not sum `cohort_customers` across ages for a customer KPI. Customer KPIs come from Customers.

## Layout and interactions

### Page 1 — Retention Overview

Top row: Total Customers, Repeat Customers, Repeat Purchase Rate, Average Days to Second Purchase.
Add median days in a tooltip/card. Main charts: customer counts by is_repeat (0 = one-time, 1 = repeat),
distribution by total_orders, and a histogram of days_to_second_purchase (30-day bins, exclude blanks).

Slicers: first_purchase_month, traffic_source, first_purchase_category, first_value_band.
A selected first-purchase month means customer acquisition cohort, not purchases made within that month.
The snapshot RPR is sensitive to cohort age; show a note and the RPR 90d card alongside it.
Do not provide is_repeat or total_orders as global slicers: they directly define the KPI and would produce tautological rates.
Do not apply order_month slicers to customer KPI cards. There is intentionally no bidirectional order/customer relationship.
Disable cross-filter interactions from the repeat-count chart to the headline KPI cards if a selected bar would confuse the denominator.

### Page 2 — Cohort Retention

Matrix: rows = CohortRetention[cohort_month], columns = cohort_index, values = Cohort Cell Retention.
Format values as Percentage with one decimal. Disable row/column grand totals.
Add a cohort-size table using Cohort Month Size and a line chart with cohort_index + Pooled Retention at Age.
Default view may show the latest 12 cohorts and ages 0–12 for readability; users can expand the date range.

Conditional formatting: background scale at 0% (pale), 5% (blue), 100% (dark blue), or use a clear continuous 0–100% scale.
Apply text contrast for dark cells. Do not replace BLANK() with 0 and do not turn on an option that displays blanks as zeros.
Show `is_partial_start_cohort` in the tooltip and label the analysis cutoff. Month 0 must equal 100%.

Only use cohort_month/cohort_index slicers on this page. Customer traffic/category/value slicers do **not** apply to the disconnected cohort summary.
Disable their sync to this page and explicitly label: **All customer segments; cohort-based filters only**.
To support segmented cohorts later, recalculate customer-level cohort activity from CompletedOrders in a new model; do not fake filtering the existing aggregate.

### Page 3 — Retention Factors

Top: Eligible Customers 90d, Repeat Customers 90d, Repeat Purchase Rate 90d.
Charts: RPR 90d by traffic_source, first_purchase_category, first_value_band.
Tooltips must include numerator, denominator, cutoff and 90-day horizon. Display sample sizes; small groups need cautious interpretation.
Add cohort-year as a slicer and compare years separately to inspect composition.

Put delivery in a visibly separate panel: delivery_band vs Delivery Repeat Rate 90d with Delivery Eligible Customers 90d.
Its follow-up starts at first delivery and excludes customers who repeated before/on delivery.
It cannot be directly compared to the other panels, whose follow-up starts at first purchase.
Label duration **created to delivered (days)**, not delay or transit time.
The delivered-to-repeat relationship is descriptive, with a selected risk set; it is not an experiment.

### Page 4 — Optional order drill-through

Drill through on user_id to display Complete order history, purchase_number, UTC order dates and order_value.
No customer names, emails, addresses or IPs are needed. Do not calculate customer KPIs by counting order rows.

## Acceptance checks

With all customer filters cleared, match notebook 03 / analysis_report.json for all headline cards.
For every selected traffic/category/value group, verify `[Repeat Customers 90d] <= [Eligible Customers 90d]`.
Check a group by manually counting rows in customer_summary.csv where eligible_90d = 1.
Check month 0 = 100%, observed empty activity = 0%, future = blank, and cohort-size denominators do not change by age.
Confirm that a cohort-year filter changes factor results and that customer slicers cannot silently change the cohort page.
The mean/median must exclude missing intervals, retain valid zeros and retain valid extremes.

## Limits

TheLook is synthetic historical snapshot data. Snapshot statuses are not reconstructed as-of histories.
The last full calendar month is a conservative working cutoff inferred from order coverage, not a certified extraction date.
Acquisition traffic is a profile proxy with unverified history. No causal uplift or financial return is claimed.
See customer_retention_methodology.md and notebooks 01–03 for actual findings, warnings, sample sizes and limitations.


## Folder reorganization note

Notebook numbering is local to Customer Retention: 01 (understanding/validation), 02 (cleaning/transformation), 03 (analysis). Sales Performance has its own independent 01-03 sequence. The code and output locations were updated for the separate analysis folders. Full notebook execution evidence refers to the run before reorganization; after the move, paths and documentation links were checked statically. Metric findings and existing CSV contents were preserved. Paths in the output inventory are relative to the `customer_retention/` analysis folder. Shared dependencies remain at `../../requirements.txt` relative to this docs directory.
