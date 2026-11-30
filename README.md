# TheLook E-commerce - Data Analyst Portfolio

Two independent Python analysis tracks share the same raw TheLook dataset and Python environment. Each track keeps its own notebooks, outputs, charts, documentation and README. Notebook numbering starts at 01 inside each track.

| Analysis | Business focus | Start here |
|---|---|---|
| Sales Performance | Monthly sales, categories, order status, AOV and revenue growth | [Sales README](sales_performance/README.md) |
| Customer Retention | Repeat purchasing, cohort retention, time to second purchase and retention factors | [Retention README](customer_retention/README.md) |

## Project structure

```text
data analyst project/
|-- dataset/                         # Seven shared raw CSVs; never modified
|-- _archive/                        # Earlier work; not part of the active workflow
`-- thelook-ecommerce-analysis/
    |-- README.md                    # Overview of both tracks
    |-- requirements.txt             # Shared Python dependencies
    |-- sales_performance/
    |   |-- README.md
    |   |-- notebooks/
    |   |   |-- 01_data_validation.ipynb
    |   |   |-- 02_cleaning_transformation.ipynb
    |   |   `-- 03_sales_performance_analysis.ipynb
    |   |-- outputs/
    |   |-- images/
    |   |-- docs/
    |   `-- dashboard/               # Power BI Desktop report
    `-- customer_retention/
        |-- README.md
        |-- notebooks/
        |   |-- 01_data_understanding_validation.ipynb
        |   |-- 02_cleaning_transformation.ipynb
        |   `-- 03_customer_retention_analysis.ipynb
        |-- outputs/
        |-- images/
        |-- docs/
        `-- dashboard/               # Power BI Desktop report
```

## Run an analysis

From this project folder, install the [shared dependencies](requirements.txt):

```powershell
python -m pip install -r requirements.txt
```

Choose one track and run its notebooks in the local **01 -> 02 -> 03** order, with a separate kernel for each notebook. Each track passes results between its notebooks through its own files; neither track requires the other to be rerun. Both read the original shared CSVs from [dataset](../dataset/).

| Track | Notebook 01 | Notebook 02 | Notebook 03 |
|---|---|---|---|
| Sales | [Validation](sales_performance/notebooks/01_data_validation.ipynb) | [Preparation](sales_performance/notebooks/02_cleaning_transformation.ipynb) | [Analysis](sales_performance/notebooks/03_sales_performance_analysis.ipynb) |
| Retention | [Understanding and validation](customer_retention/notebooks/01_data_understanding_validation.ipynb) | [Preparation](customer_retention/notebooks/02_cleaning_transformation.ipynb) | [Analysis](customer_retention/notebooks/03_customer_retention_analysis.ipynb) |

## Results and documentation

- Sales: [findings and recommendations](sales_performance/README.md), [output dictionary](sales_performance/docs/data_dictionary.md), [Power BI guide](sales_performance/docs/power_bi_guide.md).
- Retention: [findings and recommendations](customer_retention/README.md), [methodology and complete dictionary](customer_retention/docs/customer_retention_methodology.md), [Power BI guide](customer_retention/docs/customer_retention_power_bi_guide.md).
- Retention [verification evidence](customer_retention/outputs/final_verification_report.json) records the original executed analysis and the folder-reorganization audit.

The analyses use Python, Pandas, NumPy, Matplotlib and Jupyter. The active workflow does not use SQL or Seaborn. Power BI Desktop reports are included: [Sales Performance](sales_performance/dashboard/SalesPerformance.pbix) and [Customer Retention](customer_retention/dashboard/CustomerRetention_2Pages.pbix). These user-supplied files were copied and checksum-verified; their visuals and measures were not revalidated during this update.

## Verification and limitations

The displayed results were generated before the folder reorganization. After reorganization, notebook paths and documentation links were checked statically; the full pipelines were not rerun for the folder change. Raw CSVs and existing analysis results were preserved; path references and documentation were updated.

TheLook is synthetic historical snapshot data. Both tracks document metric definitions, actual findings and limitations. Results describe the supplied dataset and do not establish causal effects or represent current company performance.
