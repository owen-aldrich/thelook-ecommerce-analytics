# TheLook E-commerce - Sales Performance Analysis

A Data Analyst portfolio project using **three Python notebooks with separate responsibilities**: validation, preparation, and analysis. All five sales questions have actual calculations, charts, interpretations, and recommendations.

## 1. Project Overview

**Workflow:** raw CSVs → notebook 01 (understanding/validation) → notebook 02 (cleaning/transformation) → prepared transaction CSV → notebook 03 (analysis) → Power BI summaries.

Run these notebooks in order, using **Run All inside each file**:

| Step | Notebook | Input | Output |
| --- | --- | --- | --- |
| 1 | [01_data_validation.ipynb](notebooks/01_data_validation.ipynb) | Three raw CSVs | validation_report.json |
| 2 | [02_cleaning_transformation.ipynb](notebooks/02_cleaning_transformation.ipynb) | Same raw CSVs + validation report | sales_transactions.csv + transformation_report.json |
| 3 | [03_sales_performance_analysis.ipynb](notebooks/03_sales_performance_analysis.ipynb) | Prepared transaction CSV + stage reports | Three summary CSVs, five charts, analysis_report.json |

Each notebook starts with its own imports and input loading. No shared kernel, SQL, database, helper script, or notebook-to-notebook code execution is needed. Reports bind each stage to its inputs using checksums; rerun the earlier stages after changing source data.

## 2. Business Problem

Understand recorded sales performance over time, product-category contributions, order status, order value, and revenue growth. The project describes historical data; it does not establish causes, predict future results, or prove operational failures.

## 3. Business Questions

1. How do monthly revenue and order volume change?
2. Which categories generate the highest revenue?
3. What is the status distribution and completion rate?
4. How does monthly AOV change?
5. How does revenue grow month over month?

All five questions are answered in separate sections of notebook 03. These five questions form the Sales Performance track. See the separate [Customer Retention track](../customer_retention/README.md).

## 4. Dataset Description

| Original CSV | Rows | Grain |
| --- | ---: | --- |
| orders.csv | 125,226 | One order |
| order_items.csv | 181,759 | One order item |
| products.csv | 29,120 | One product, across 26 categories |

The three original files are in the workspace's sibling [shared dataset directory](../../dataset/). Other supplied tables are not required by these five questions. Notebook 01 inspects the raw files, notebook 02 joins them in Python, and notebook 03 reads only the prepared transaction CSV; no database table is required.

Raw UTC date coverage is **2019-01-06 05:30:00 through 2024-01-17 19:46:14.316147**. Prepared timestamps are truncated to seconds; raw values retain their original microseconds. TheLook is public synthetic educational data. Exact local extraction lineage, source currency, and an authoritative status dictionary are not independently confirmed.

## 5. Tools & Technologies

- **Python/Pandas:** validation in notebook 01, preparation in notebook 02, and metric calculation in notebook 03.
- **Decimal/NumPy:** consistent six-decimal money precision and exact integer-unit sums.
- **Matplotlib:** five actual analysis charts.
- **VS Code/Jupyter:** three readable, independently executable notebooks.
- **Power BI:** [SalesPerformance.pbix](dashboard/SalesPerformance.pbix) is included.

```text
sales_performance/
├── README.md
├── notebooks/
│   ├── 01_data_validation.ipynb
│   ├── 02_cleaning_transformation.ipynb
│   └── 03_sales_performance_analysis.ipynb
├── outputs/                 # transaction CSV + three summaries + three stage reports
├── images/                  # five actual charts
├── docs/                    # column dictionary and Power BI guide
└── dashboard/               # reserved for Power BI
```

Earlier SQL work is preserved in the verified backup outside the portfolio under the workspace's `_archive/` folder. It is historical reference, not a dependency or second workflow to maintain.

## 6. Data Validation Findings

Python checks required columns/values, duplicate identifiers, integer/numeric formats, zero/negative prices, observed status values, UTC timestamp patterns/calendar validity, order-item relationships, order coverage, item counts, status consistency, and product-category relationships.

No anomalies were found in the fields and relationships required for these metrics on the current snapshot. The initial report can also record nonzero findings for review; it does not require a zero count to be saved. In particular:

- 0 unmatched items/orders/products; 0 orders without items; 0 order item-count or status mismatches.
- 0 missing values in required fields; no duplicate order, item, or product IDs.
- 0 invalid/nonfinite, zero, or negative sale prices.
- 0 invalid timestamp patterns/calendar values after accepting both whole-second and six-microsecond UTC source formats.
- 0 missing categories, edge-whitespace issues, or category labels differing only by case.

Two product names and 24 brands are blank and retained because these fields are not used in the metrics. The entire dataset is not described as universally free of missing data. Notebook 01 records findings and saves either passed or needs_review. A dependent check that cannot run safely is recorded as skipped (null count), never silently passed. Missing essential columns or changing source files still stop the process. Notebook 02 accepts either initial report status after verifying source checksums, works on copies, and reruns the same quality checks after cleaning. Remaining issues are saved and then stop preparation before transformation/export. Notebook 03 accepts only a passed preparation report matching its CSV and validation report. No stage silently deletes rows.

**Date lesson:** the original investigation found 3,063 source timestamps with six microsecond digits. Those timestamps are valid; a validation rule that excludes that format can wrongly reject them. Current validation accepts them, and transformation truncates only the prepared output to whole seconds.

## 7. Data Cleaning & Transformation

Notebook 02 follows **review findings → clean working copies → revalidate → transform → export**. No cleaning corrections are applied on this snapshot because validation found no issues in the required fields. There is no automatic edge-whitespace removal; corrections must address verified findings and be recorded in the cleaning log. Missing prices, impossible dates, and duplicate identifiers require justified corrections in the cleaning cell; values are not invented and records are not automatically dropped. The post-cleaning assert is the gate to transformation and export.

Transformation steps after that gate:

1. Convert validated IDs and item counts to integers.
2. Parse timestamps as UTC, then truncate fractions to seconds without rounding.
3. Derive order_month from order creation time.
4. Normalize sale prices to six decimals using Decimal/ROUND_HALF_UP. Integer millionths retain exact additive sums; these money units are unrelated to timestamp microseconds.
5. Join items to orders/products with many-to-one validation. Keep one row per item and all order statuses, and derive completed-only revenue.

**No raw rows are deleted, no missing values are invented, and no category labels are changed.** Existing price precision is retained for comparability: 97,687 item values change by less than one millionth when normalized; the completed-revenue delta versus the long-decimal source is **0.0034096450845977 source units**. Initial findings and source hashes are recorded in [validation_report.json](outputs/validation_report.json); cleaning actions, post-cleaning checks, transformation impacts, and CSV checks are in [transformation_report.json](outputs/transformation_report.json).

Preparation runs only in notebook 02. Notebook 03 does not repeat it: it loads the prepared CSV and performs business analysis. The complete ordered workflow regenerates all outputs from raw CSVs.

## 8. Metric Definitions

| Metric | Definition |
| --- | --- |
| Revenue | Sum of item prices for orders.status = Complete |
| Completed Orders | Distinct order IDs with Complete status |
| Total Orders | Distinct order IDs across all statuses |
| AOV | Completed revenue / completed orders |
| Completion Rate | Completed orders / total orders × 100 |
| MoM Growth | (Current revenue − previous calendar-month revenue) / previous revenue × 100 |
| Month | UTC order creation month, not payment/completion month |

Calendar months are continuous. Undefined ratios stay blank when the denominator is zero or no previous month exists. Revenue is additive; category distinct-order counts and ratios are not. Completion rate is a snapshot share, not final mature-cohort success. Revenue is a completed-sales proxy, not reconstructed accounting/cash revenue.

## 9. EDA & Business Analysis Results

| Question | Actual result |
| --- | --- |
| Monthly sales | December 2023 is the highest-revenue nonpartial month: **179,674.56**, with **2,085 completed orders** and **8,347 total orders** |
| Categories | **Outerwear & Coats: 329,564.11**, or **12.14%** of completed revenue; top five categories contribute **43.64%** |
| Status/completion | **31,354 / 125,226 = 25.04%** Complete |
| AOV | Overall **86.62**; 2023 monthly AOV ranges **83.89–89.55** |
| MoM | **41 of 58** comparable month pairs grow; December 2023 grows **21.90%** versus November |

Overall completed revenue is **2,715,783.746481** source units. Notebook 03 contains all 61 monthly observations, 26 category results, and five status groups. January 2019 and January 2024 are partial boundary months; like-for-like MoM excludes pairs involving them.

![Monthly sales](images/01_monthly_sales.png)

## 10. Key Insights

Revenue and completed volume increase together through 2023, while AOV changes relatively little. Revenue concentration is material in the top five categories. Shipped/Processing are unresolved snapshot states, so completion rate alone cannot establish fulfillment quality. Large early MoM percentages have a small-base effect. Boundary-month totals are not interpreted as full-month performance.

## 11. Business Recommendations

- Monitor completed volume and AOV separately when interpreting revenue movement.
- Review margins and stock for leading categories before changing promotions/inventory; revenue does not prove ROI.
- Analyse order-age cohorts before diagnosing fulfillment delays.
- Treat bundling/cross-sell as an experiment hypothesis, measuring AOV, margin, and completion together.
- Expose partial-month flags and use mom_comparable = 1 for comparable-month growth.

## 12. Limitations

Historical/synthetic data cannot establish current company performance, causal campaign effects, or forecasts. Currency, extraction lineage, payments, taxes, discounts, shipping charges, and refund cash flows are not independently verified. Statuses have mixed cohort ages. Internal-month daily completeness is not independently certified. Six-decimal price normalization is disclosed. One order can span categories: category completed-order counts sum to 44,267 rather than 31,354 unique completed orders globally.

## 13. Power BI Dashboard Preparation

| Generated output | Rows | Grain |
| --- | ---: | --- |
| sales_transactions.csv | 181,759 | One order item, all statuses |
| monthly_sales.csv | 61 | One calendar month |
| category_performance.csv | 26 | One category, Complete orders |
| order_status.csv | 5 | One order status |

Notebook 02 writes sales_transactions.csv; notebook 03 writes the three summaries. Each stage reloads its outputs only for verification. Analysis checks and totals are in [analysis_report.json](outputs/analysis_report.json). Begin with the three summary tables separately; do not join aggregates directly to the item fact. Percentages use 0–100; divide by 100 before Power BI percentage formatting. Money columns use six decimal places; exact reconciliation uses integer millionths. See the [data dictionary](docs/data_dictionary.md) and [Power BI guide](docs/power_bi_guide.md).

## 14. How to Reproduce the Analysis

1. Put orders.csv, order_items.csv, and products.csv in `../../dataset/` relative to the sales_performance folder.
2. From the `sales_performance/` folder, install the shared requirements:

```powershell
python -m pip install -r ../requirements.txt
```

3. In VS Code, select a Python kernel and **Run All** in **01_data_validation.ipynb**. Review the displayed data and 36 input checks. A needs_review report records issues to handle in notebook 02; do not delete findings to force a zero count.
4. Open **02_cleaning_transformation.ipynb** and **Run All**. It reads the initial report and checks source hashes. Review the cleaning cell, rerun post-cleaning validation, then proceed to transformation and sales_transactions.csv export only after the gate passes. If the gate fails, return to cleaning; the report retains the remaining issues and notebook 03 is blocked.
5. Open **03_sales_performance_analysis.ipynb** and **Run All**. It loads the prepared CSV, calculates all five analyses, and exports the three summaries/charts.
6. Review the three stage reports in outputs/, then import the CSVs into Power BI.

The notebooks use separate kernels and explicit file handoffs; never rely on variables from another open notebook. If raw data changes, rerun **01 → 02 → 03**. If the prepared CSV is edited, rerun 02 rather than bypassing its checksum check. Stage 01 writes its initial report even when value issues exist. Stage 02 marks its report in_progress while running, writes needs_review if post-cleaning checks fail, and writes a passed report plus transaction CSV only after preparation succeeds. Stage 03 writes only its three summaries, charts, and analysis report. Do not bypass a failed post-cleaning gate or overwrite the raw sources.

No database, helper scripts, notebook generators, or pre-existing transaction CSV is needed for a full ordered run. Original raw CSVs are never modified. Outputs/reports are regenerated at their owning stage. The earlier combined notebook is preserved in the verified backup outside the portfolio folder. The supplied Power BI Desktop report is available at [SalesPerformance.pbix](dashboard/SalesPerformance.pbix).



## Folder organization and execution evidence

This analysis is self-contained under `sales_performance/`: notebooks, outputs, images, docs and the dashboard folder. The raw dataset is shared at `../../dataset/`; Python dependencies are shared in `../requirements.txt`. Notebook numbering is local to this analysis. See the [project overview](../README.md) for both analysis tracks.

The existing notebook results were produced before the folder reorganization. After reorganization, notebook paths and documentation links were checked statically; the complete Sales pipeline was not rerun as part of the folder move. Business calculations and existing analysis outputs were preserved.
