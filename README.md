# Operational Performance Analytics Dashboard

A portfolio Business Intelligence project built around a sales dataset, a Power BI report, a dashboard preview image, and a collection of SQL analysis queries.

## Repository contents
- `Sales_dataset.csv` — source sales dataset.
- `Sales_project.sql` — SQL examples for inspecting sales, profit, regional revenue, monthly sales and product performance.
- `Sales_project_dashboard.pbix` — Power BI report file.
- `Dashboard.png` — exported dashboard preview.

## Analysis focus
- Revenue and profit totals
- Sales by region
- Monthly sales trends
- Product-level sales ranking
- Customer and order metrics shown in the Power BI report

## Tools
Power BI · SQL (MySQL-style query syntax) · CSV / Excel data workflow

## Open the project
1. Download or clone this repository.
2. Open `Sales_project_dashboard.pbix` in Power BI Desktop.
3. If refreshing the report, verify the source-file path and data types in Power Query.
4. Review `Sales_project.sql` in a compatible MySQL environment after creating/selecting the `Sales_Project` database and loading the `sales_data` table.

The SQL file contains analysis queries; it does not itself create the database or load the CSV. The repository does not include a separate automated ETL pipeline, production database service, or documented DAX measure catalogue. Verify model relationships, refresh settings, and measure definitions in Power BI Desktop before presenting them as implemented features.

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)

Academic and portfolio demonstration. Validate source data and business definitions before using results for operational decisions.
