# Power BI Import and Modeling Guide

The four CSV files in `../outputs/` (relative to this guide) contain actual prepared/analysed data, not dashboard mockups. Notebook 01 validates the raw sources, notebook 02 writes sales_transactions.csv, and notebook 03 generates the three summary CSVs. Run them in that order. The supplied Power BI Desktop report is included at [SalesPerformance.pbix](../dashboard/SalesPerformance.pbix). This guide remains the reference for importing and rebuilding the report.

## Import

1. In Power BI Desktop, use **Get data → Text/CSV** for each required CSV, then open **Transform Data** to confirm column types and locale. Files use UTF-8, comma delimiters, a dot decimal separator, and ISO dates. See Microsoft's [Text/CSV connector](https://learn.microsoft.com/en-us/power-query/connectors/text-csv).
2. Set IDs, counts, flags, and `*_microunits` to **Whole number**. Set `order_month` to **Date**. Parse `order_created_at_utc` as UTC datetime/timezone in Power Query, preserving the `Z` semantics; prepared timestamps are truncated to whole seconds, and monthly grouping is already supplied in UTC. Monetary `*_microunits` are unrelated to timestamp precision and remain unchanged.
3. Keep revenue/AOV as **Decimal number** or use the integer microunit measures below. Power BI's fixed decimal type has only four decimal places, so importing six-decimal amounts as fixed decimal changes precision. See [Power BI numeric types](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-data-types).
4. Percentage fields ending in `_pct` already contain values on a **0–100 scale**. For Power BI's percentage format, divide them by 100 first. Do not format `25.037931` directly as a percentage or it will display approximately `2,503.79%`.
5. Empty CSV cells for AOV/MoM mean undefined values, not zero. Preserve them as null/blank.

## Choose a model deliberately

For a quick review, use `monthly_sales`, `category_performance`, and `order_status` as **separate summary tables with no relationships between them**. Their grains differ; a direct join can multiply revenue. Monthly AOV is not additive, and overall AOV is not the unweighted average of monthly AOV.

For an interactive model, use `sales_transactions` as the fact table (one row per order item). The validated Python product join already includes category on each item. Create a unique date dimension and a unique category dimension, with one-to-many, single-direction relationships to the fact. The supplied `order_month` can be related to the first day of each month in the date dimension for monthly reporting. Keep the summary CSVs disconnected as reconciliation tables. Do not relate an aggregate category table directly to the transaction fact. See Microsoft's [star schema guidance](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema).

## Example measures on sales_transactions

```dax
Completed Revenue =
DIVIDE(SUM(sales_transactions[completed_revenue_microunits]), 1000000)

Total Orders =
DISTINCTCOUNT(sales_transactions[order_id])

Completed Orders =
CALCULATE(
    DISTINCTCOUNT(sales_transactions[order_id]),
    sales_transactions[order_status] = "Complete"
)

AOV =
DIVIDE([Completed Revenue], [Completed Orders])

Completion Rate =
DIVIDE([Completed Orders], [Total Orders])
```

Format Completion Rate as a percentage: this DAX measure returns a 0–1 ratio. [`DIVIDE`](https://learn.microsoft.com/en-us/dax/divide-function-dax) returns blank when the denominator is zero unless another result is specified. Define the revenue measure's intended interaction with status slicers before building the report.

Total Orders can be recovered from the transaction fact **for this validated snapshot** because every order has at least one item. If future inputs contain orders without items, use an order-grain fact for order metrics rather than dropping those orders from the denominator.

Completed orders by category are **not additive**: the same order may contain several categories. Use distinct counts in the relevant filter context. Revenue is additive across categories at the item grain.

## Coverage and acceptance checks

- For fair MoM interpretation, filter `monthly_sales[mom_comparable] = 1`. `is_partial_period = 1` marks the two boundary months. Raw MoM is still exported for traceability, including boundary periods, but is not treated as a like-for-like business change.
- A missing calendar month is retained with zero orders/revenue; AOV and growth from a zero prior revenue remain blank. The first observed month has no MoM value.
- Compare loaded row counts, revenue, distinct orders, and status totals with `analysis_report.json` (business totals), `transformation_report.json` (transaction rows), and the README before building visuals.
- Do not apply a currency symbol until the source currency has been confirmed. These files use the source's `sale_price` units, with no FX, tax, discount, or payment adjustments inferred.
- The current dataset ends on 17 January 2024. These are historical results, not current company performance.


## Folder organization

This guide belongs to the Sales Performance analysis. Its notebooks, CSVs and charts are in `../notebooks/`, `../outputs/` and `../images/` relative to this guide. Raw CSVs remain shared at `../../../dataset/`. Install shared dependencies from the analysis folder with `python -m pip install -r ../requirements.txt`. Notebook numbering is local to Sales Performance (01-03); Customer Retention has a separate sequence. Existing notebook results were generated before folder reorganization; paths and links were checked statically after the move.
