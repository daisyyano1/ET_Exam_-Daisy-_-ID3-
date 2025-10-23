1. Project Overview

End-to-end ETL pipeline for the Online Retail II dataset.
A 9 000-row sample was extracted, validated, transformed, and visualized to prepare clean, analysis-ready data for loading into a data warehouse.

2. Data Source

Transactions from a UK-based online store (2009-2011) including invoices, quantities, prices, and customer info.

3. ET Phases

Extract:

Loaded dataset, sampled 9 000 rows.

Split into 80 % raw / 20 % incremental subsets.

Transform:

Removed duplicates and invalid values.

Filled missing Description and Customer ID.

Standardized types and created:

TotalValue = Quantity × Price

Month, Year, and CustomerType.

Exported:

transformed_full.csv

transformed_incremental.csv

4. Tools Used

Python • Pandas • NumPy • Matplotlib • Jupyter Notebook

5. Steps to Run

Place online_retail_II.csv in your working folder.

Open the Jupyter notebook and run all cells.

Outputs appear in /transformed/ as:

transformed_full.csv

transformed_incremental.csv

6. Sample Outputs

Sales by Year – revenue growth over time.

Monthly Trend – seasonal performance.

Customer Type – Guest vs Registered contributions.
