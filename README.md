# Operational Performance Analytics Dashboard

A business-intelligence portfolio project that explores sales performance through a Power BI report, a source CSV dataset and a set of SQL analysis queries.

## Business questions explored
- How much revenue and profit does the dataset record?
- How do sales vary across regions?
- What are the monthly sales patterns?
- Which products contribute the most sales?
- What customer and order indicators are available in the report?

## Project assets
- `Sales_dataset.csv` — source dataset.
- `Sales_project.sql` — SQL queries for sales, profit, regional, monthly and product analysis.
- `Sales_project_dashboard.pbix` — Power BI report.
- `Dashboard.png` — exported dashboard preview.

## Explore the report
1. Clone or download the repository.
2. Open the PBIX file in Power BI Desktop.
3. If refreshing, verify the CSV source path and data types in Power Query.
4. For the SQL examples, create/select the `Sales_Project` database and load the CSV into a table named `sales_data` before running the queries.

## Tech
Power BI · SQL (MySQL-style syntax) · CSV · Excel data workflow

## Scope and reproducibility
The SQL file contains analysis queries; it does not create the database or load the CSV. The repository does not include a separate automated ETL service or a documented DAX measure catalogue. Inspect the PBIX model, relationships and measure definitions before presenting additional functionality as implemented. Validate business definitions and source-data quality before using the results for decisions.

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)
