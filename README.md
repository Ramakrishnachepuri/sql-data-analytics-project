# SQL Data Analytics Project

A set of SQL Server scripts that take a sales star schema from first exploration to reusable customer and product reports. Each script answers one kind of business question, so the analysis can be reviewed, repeated and extended instead of living in one-off queries.

This is a portfolio project. It works on a Gold layer star schema with three tables: `dim_customers`, `dim_products` and `fact_sales`.

## Business questions it answers

- What does the data contain: which tables, countries, categories and products?
- What are the headline numbers: total sales, quantity, average price, orders, products and customers?
- Which products and customers bring in the most and the least revenue?
- How are sales changing month by month and year by year, and what is the running total?
- Which products are above or below their own average, and how did they do against the previous year?
- How do customers split into VIP, Regular and New segments, and how do products split by cost range?
- Which categories contribute the most to total sales?

## Analysis flow

```mermaid
flowchart LR
    A["Explore<br/>database, dimensions, dates"] --> B["Measure<br/>key metrics, magnitude"]
    B --> C["Rank<br/>top and bottom performers"]
    C --> D["Trend<br/>change over time, cumulative, performance"]
    D --> E["Segment<br/>customers and products, part-to-whole"]
    E --> F["Report views<br/>gold.report_customers, gold.report_products"]
```

## Scripts

| Script | What it does | Main SQL techniques |
|---|---|---|
| `00_init_database.sql` | Drops and recreates the `DataWarehouseAnalytics` database, creates the `gold` schema and tables, and loads them from CSV with `BULK INSERT` | DDL, BULK INSERT |
| `01_database_exploration.sql` | Lists tables and columns | INFORMATION_SCHEMA |
| `02_dimensions_exploration.sql` | Distinct countries, categories, subcategories and products | DISTINCT, ORDER BY |
| `04_measures_exploration.sql` | Key business metrics in one report | SUM, COUNT, AVG, UNION ALL |
| `05_magnitude_analysis.sql` | Customers, products, revenue and items sold by country, gender, category and customer | GROUP BY |
| `06_ranking_analysis.sql` | Top 5 and bottom 5 products, top 10 customers by revenue, customers with the fewest orders | TOP, RANK, ROW_NUMBER |
| `07_change_over_time_analysis.sql` | Monthly and yearly sales, customers and quantity | DATETRUNC, FORMAT, date parts |
| `08_cumulative_analysis.sql` | Running total of sales and moving average price | SUM() OVER, AVG() OVER |
| `09_performance_analysis.sql` | Yearly product sales against the product average and the previous year | LAG, window averages, CASE |
| `10_data_segmentation.sql` | Products by cost range; customers as VIP, Regular or New | CASE, CTEs |
| `11_part_to_whole_analysis.sql` | Share of total sales by category | SUM() OVER |
| `12_report_customers.sql` | Creates the view `gold.report_customers` | CTEs, segmentation, KPIs |
| `13_report_products.sql` | Creates the view `gold.report_products` | CTEs, segmentation, KPIs |

There is no script numbered 03 in this repository.

## Report views

**`gold.report_customers`** brings together, for each customer: age group, segment (VIP, Regular, New), total orders, total sales, total quantity, total products, lifespan in months, recency (months since last order), average order value and average monthly spend.

**`gold.report_products`** brings together, for each product: category, subcategory and cost, a revenue segment (High-Performer, Mid-Range, Low-Performer), total orders, sales, quantity, unique customers, lifespan, recency, average order revenue and average monthly revenue.

## How to run

You need SQL Server and SQL Server Management Studio or Azure Data Studio.

There are two ways to get the `gold` tables the scripts query:

1. **Use `00_init_database.sql`.** It expects three CSV files (`gold.dim_customers.csv`, `gold.dim_products.csv`, `gold.fact_sales.csv`) at `C:\sql\sql-data-analytics-project\datasets\csv-files\`. These CSV files are not included in this repository, so update the paths to wherever your copies are. Note that this script drops the `DataWarehouseAnalytics` database if it already exists.
2. **Use the Gold layer from [SQL-Data-Warehouse-Project](https://github.com/Ramakrishnachepuri/SQL-Data-Warehouse-Project).** Its views `gold.dim_customers`, `gold.dim_products` and `gold.fact_sales` have the same column names, so you can run scripts 01 to 13 in that database.

Then run the scripts in number order. Scripts 01 to 11 are read-only queries. Scripts 12 and 13 create (or replace) the two report views, which you can query like any table:

```sql
SELECT * FROM gold.report_customers;
SELECT * FROM gold.report_products;
```

## Tech stack

SQL Server, T-SQL, window functions, CTEs, views.

## Author

Ramakrishna Chepuri. Portfolio: [ramakrishnachepuri.github.io](https://ramakrishnachepuri.github.io/) · LinkedIn: [ramakrishna-chepuri](https://www.linkedin.com/in/ramakrishna-chepuri/)

## License

[MIT](LICENSE)
