# KPI Dictionary & Data Quality Contract

## Project Overview
This project focuses on developing a KPI dictionary and establishing a data quality framework using a sample retail orders dataset. It demonstrates how business metrics and data validation techniques can support accurate reporting and business decision-making.

## Project Objectives
- Define and document eight business KPIs.
- Establish measurable data quality rules and acceptance criteria.
- Identify missing, duplicate, invalid, and inconsistent data.
- Perform data profiling using Python.
- Create a structured data quality contract with escalation procedures.

## Tools & Technologies
- Microsoft Excel
- Python
- Pandas
- Google Colab
- GitHub

## Key Performance Indicators (KPIs)
1. Total Revenue
2. Total Orders
3. Average Order Value
4. Total Quantity Sold
5. Average Discount
6. Paid Orders
7. Pending Orders
8. Refunded Orders

Each KPI is documented with its definition, formula, data grain, filters, owner, and refresh frequency.

## Data Quality Dimensions
The project evaluates five major dimensions:

- **Completeness:** Checks missing values in required fields.
- **Uniqueness:** Identifies exact duplicate records and repeated order IDs.
- **Validity:** Checks dates, quantities, discounts, and unit prices.
- **Consistency:** Identifies whitespace and inconsistent text capitalization.
- **Freshness:** Evaluates data freshness and documents the need for a source extraction timestamp.

## Key Data Profiling Findings
Results from the sample dataset:

| Metric | Result |
|---|---:|
| Total records | 12 |
| Total columns | 9 |
| Overall completeness | 97.22% |
| Order ID completeness | 100% |
| Exact duplicate rows | 1 |
| Invalid or missing order dates | 2 |
| Invalid quantities | 2 |
| Invalid discounts | 2 |
| Invalid unit prices | 0 |

**Freshness note:** A source extraction timestamp was unavailable, so actual dataset freshness could not be verified.

## Data Quality Contract
The contract defines:
- Data quality rules and measurements.
- Acceptance thresholds.
- Failure conditions and corrective actions.
- Responsible owners and refresh frequency.
- Escalation procedures for quality issues.

## Project Files
- `Retail_Data_Analysis.xlsx` – KPI analysis and Excel dashboard.
- `KPI_Dictionary_and_Data_Quality_Contract.xlsx` – Data quality contract and related documentation.
- `Retail_Data_Profile_Notebook.ipynb` – Executable Python data profiling notebook.
- `retail-orders-raw.csv` – Sample raw retail dataset.
- `retail_data_profile_summary.csv` – Data profiling summary.

## How to Run the Python Notebook

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook**.
3. Upload `Retail_Data_Profile_Notebook.ipynb`.
4. Open the Files panel using the folder icon.
5. Upload `retail-orders-raw.csv` into the Colab session.
6. Run the notebook cells from top to bottom.
7. The profiling results will be displayed, and `retail_data_profile_summary.csv` will be generated.

**Note:** The notebook expects the CSV filename to be exactly `retail-orders-raw.csv`.

## Conclusion
This project demonstrates practical skills in KPI development, data profiling, data quality monitoring, and business reporting. It highlights the importance of reliable data in generating meaningful business insights and supporting informed decisions.

---
**Project Category:** Data Analytics | KPI Development | Data Quality Management
