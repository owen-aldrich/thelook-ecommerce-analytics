# TheLook E-commerce - Customer Retention Analysis


## Project overview and business objective

The second analysis track measures repeat purchasing, monthly cohort retention, time to second purchase,
and associations with first-purchase characteristics. It has its own notebooks and outputs, separate from [Sales Performance](../sales_performance/README.md).
It uses **Python, Pandas, NumPy, Matplotlib and Jupyter**; **Power BI** is the presentation handoff.
No Seaborn or SQL is used in this track. The supplied Power BI Desktop report is available at [CustomerRetention_2Pages.pbix](dashboard/CustomerRetention_2Pages.pbix).

## Business questions and methodology

1. What percentage of purchasing customers place a second eligible order?
2. How does monthly retention vary by first-purchase cohort?
3. How many days pass between first and second purchases?
4. Which first-purchase/profile factors are associated with repeat purchasing?

An eligible purchase is one distinct **Complete** order. User ID is validated against users and item-level IDs.
Customer denominators exclude registered users without a Complete order. Cohorts use the first **observed** Complete purchase.
Q1/Q3 use the full snapshot; Q2/Q4 use the last full-month working cutoff, **2023-12-31 UTC**.
Factor comparisons use complete 90-day follow-up. Delivery uses a separate first-delivery landmark risk set
so delivery information precedes the measured repeat purchase. All rates retain their actual denominators.

## Dataset and data-quality findings

All seven supplied CSVs were inspected:

| table | rows | columns |
| --- | --- | --- |
| distribution_centers | 10 | 4 |
| inventory_items | 490705 | 12 |
| order_items | 181759 | 11 |
| orders | 125226 | 9 |
| products | 29120 | 9 |
| users | 100000 | 15 |
| events | 2431963 | 13 |

Orders, order_items, products and users are used in the analysis. Inventory/distribution tables were validated
but are unnecessary for the questions. Events were fully profiled in chunks and were not forced into a factor model.
The raw UTC order period is 2019-01-06 05:30:00+00:00 through 2024-01-17 19:46:14.316147+00:00.

**127 validation checks** found zero blocking/review issues. Warnings remain visible:
35,872 items have created timestamps after shipped timestamps; 1,125,671 events have anonymous users;
1,306,292 known event user IDs use integer-valued `.0` notation. Known event users match users after numeric validation.
Status-dependent missing shipment timestamps and unused missing product metadata are retained.
No source rows were removed or imputed; no raw CSVs were edited. Purchase time uses orders.created_at.

## Key findings

| Question | Actual result |
|---|---|
| Repeat purchase | **3,309/27,703 = 11.94%**; 31,354 Complete orders |
| Cohort retention | **60 monthly cohorts** through Dec 2023; month 0 =100%; month-1 pooled = **1.300%** (313/24,075) |
| Purchase interval | Mean **286.94 days**, median **189.00 days**, among observed repeat customers |
| Comparable 90-day repeat | **626/21,423 = 2.922%**; traffic/category/value comparisons report group sizes and Wilson intervals |

First-value quartiles have similar 90-day repeat rates (2.87–3.07%), without a monotonic value trend.
In the delivery landmark analysis, 0–2 days has a 3.39% repeat rate (n=2,831) versus 2.61% for >6 days (n=2,910),
with overlapping Wilson intervals. Repeat customers have longer median observed follow-up (525.3 vs 332.6 days),
which supports using comparable observation windows. Cohort-year differences remain after fixing the horizon.

The Q4 results are associations rather than causal effects. Exact group tables, diagnostic gaps, cohort-year
standardization and status/horizon sensitivity are in notebook 03 and the methodology document.

![Customer repeat purchase summary](images/01_repeat_purchase.png)

## Business recommendations

- Test second-purchase reminders with a randomized control; measure incremental 90-day RPR, contribution margin and unsubscribes.
- Monitor mature cohorts, preserve blank future cells, and distinguish snapshot repeat rate from equal-horizon repeat rate.
- Audit acquisition attribution and economics before reallocating traffic budgets; observed source rankings are not causal evidence.
- Audit inconsistent item timestamps and retain the first-delivery landmark when studying delivery associations.

No unmeasured retention/revenue uplift is claimed. Full finding→action→rationale→KPI chains are in notebook 03.

## Limitations

TheLook is synthetic historical snapshot data. Status as-of histories and an authoritative extraction date are unavailable.
The first/last source months are partial; Q2/Q4 exclude the final partial month and flag the initial cohort.
First observed purchases may not be first-ever purchases. Interval statistics condition on observed repeat and are subject
to censoring/selection. Equal follow-up does not remove cohort confounding. Traffic attribution history, source currency,
CAC, margin, estimated delivery dates and causal campaign effects are not established. Age is not treated as historical age.
Delivery results use a distinct risk set and must not be compared directly to the other factor rates.

## Files and reproduction

| Run order | Notebook | Main outputs |
|---|---|---|
| 01 | [Data understanding and validation](notebooks/01_data_understanding_validation.ipynb) | Validation report, all-table schema/profile |
| 02 | [Cleaning and transformation](notebooks/02_cleaning_transformation.ipynb) | completed_orders.csv, customer_summary.csv, transformation report |
| 03 | [Customer retention analysis](notebooks/03_customer_retention_analysis.ipynb) | cohort_retention.csv, eight charts, analysis report |

Outputs are isolated in `outputs/`; charts in `images/`.
Reuse the shared `../requirements.txt`. Supply all seven raw CSVs in `../../dataset/`, then **Run All 01 → 02 → 03**
with separate Python kernels. The Sales pipeline does not need to be rerun. The notebooks contain all runtime code;
no generator/helper script is required. Reports verify inputs with SHA-256 and block unresolved preparation issues.

All three retention notebooks executed successfully before the folder reorganization. Transformation and analysis assertions verify unique grains,
customer/order and money reconciliation, nonnegative intervals, month0=100%, bounded retention, future blanks,
CSV roundtrips, numerator/denominator consistency and source preservation.
See [final verification](outputs/final_verification_report.json) for the original execution/preservation evidence and the folder-reorganization audit.

## Power BI dashboard guide

Import **customer_summary.csv** (27,703 customers), **completed_orders.csv** (31,354 orders)
and **cohort_retention.csv** (3,600 cohort-age rows). Use customer-based KPI cards and ratios of summed counts.
Keep the cohort summary disconnected and give it only cohort-based filters; profile slicers must not pretend to filter
the existing cohort aggregate. Distinguish zero retention from unobservable periods.

See the [Power BI guide](docs/customer_retention_power_bi_guide.md) for DAX, relationships, layout, slicers,
matrix formatting and acceptance checks. See [methodology, findings and complete column dictionary](docs/customer_retention_methodology.md)
for detailed learning notes and all four answers. The supplied PBIX is included in `dashboard/`.


## Folder organization and execution evidence

This folder contains its own `notebooks/`, `outputs/`, `images/`, and `docs/`. Notebook numbering starts at 01 for this analysis and is independent of Sales Performance. The raw dataset is shared at `../../dataset/`; dependencies remain shared in `../requirements.txt`.

From this folder, install dependencies with `python -m pip install -r ../requirements.txt`, then run notebooks **01 -> 02 -> 03** using separate kernels. No Sales rerun is required.

The displayed notebook results and analysis checks were produced before the folder reorganization. After the move, paths and documentation links were checked statically; the entire pipeline was not rerun for this structural change. Existing metric results and CSV contents were preserved. See the [project overview](../README.md) for the complete structure.
