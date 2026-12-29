# Superstore Professional Executive Sales Dashboard

An interactive Power BI report built for Task 2 of the Datheon Data Analytics & Power BI internship. The dashboard tracks sales and profitability from 2015 to 2018, with filters for order date and region.

## Dashboard features

- **KPI cards:** Total Sales, Total Profit, Total Orders, Profit Margin, and YoY Sales Growth
- **Monthly Sales Trend:** Tracks sales over time
- **Total Sales by Region:** Compares West, East, Central, and South
- **Sales by Category:** Uses a treemap to show the sales mix
- **Key Business Insights:** Highlights category performance, regional sales, seasonality, and the relationship between discounts and profitability

## Data model

The report uses a star schema with `Fact_Orders`, `Dim Customer`, `Dim Product`, and `Calendar` tables. DAX measures calculate the KPIs.

## Key findings

- Technology leads category sales at approximately 0.84M.
- The West leads regional sales at approximately 0.73M, followed by the East.
- November showed strong sales across multiple years.
- In the earlier exploratory analysis, higher discounts were associated with lower profitability.

## Project files

- `Superstore_Professional_Executive_Dashboard.pbix` — Editable Power BI report
- `Superstore_Executive_Dashboard.pdf` — Static dashboard export
- `superstore_sales.csv` — Source dataset

## Tool

Microsoft Power BI Desktop