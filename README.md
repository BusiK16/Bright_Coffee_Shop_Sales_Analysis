# ☕ Bright Coffee Shop – Sales Performance Analysis

## Project Overview

This project focuses on analysing historical sales data from Bright Coffee Shop to understand sales performance, product contribution and customer purchasing patterns at different times of the day.

The business appointed a new CEO with the objective of increasing revenue and improving product performance. Using SQL and data visualisation, I analysed transaction records to identify the products generating the most revenue, the busiest trading periods and differences in sales performance across store locations.

The purpose was to turn raw transactional data into meaningful business insights that could support better operational and sales decisions.

## Business Objectives

The analysis aimed to answer the following business questions:

- Which product categories generate the highest revenue?
- Which product types contribute most to sales?
- What time of day does the business perform best?
- How does sales performance differ across store locations?
- Which products perform well during different trading periods?
- What actions can management take to improve sales performance?

## Dataset Overview

The project uses the Bright Coffee Shop Sales dataset, containing daily transactional information.

| Dataset characteristic | Description |
|---|---|
| Total records | 149,116 |
| Reporting period | 1 January – 30 June 2023 |
| Store locations | 3 |
| Main data type | Transactional sales data |
| Main analytical focus | Revenue, quantity and product performance |

### Important columns

- `transaction_id` – Unique transaction identifier.
- `transaction_date` – Date of the transaction.
- `transaction_time` – Time of the transaction.
- `transaction_qty` – Number of items purchased.
- `store_location` – Location where the transaction occurred.
- `product_category` – Broad product classification.
- `product_type` – Specific product type.
- `product_detail` – Product description.
- `unit_price` – Price per unit.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Databricks | Data storage, processing and SQL analysis |
| SQL | Data transformation, aggregation and business analysis |
| Microsoft Excel | Pivot tables, charts and sales dashboard |
| Data Studio | Interactive sales performance visualisation |
| GitHub | Project documentation and version control |

## Analytical Process

### 1. Data Preparation

The original dataset was prepared for analysis and loaded into Databricks.

The preparation process included:
- Converting the original Excel dataset into CSV format.
- Loading the dataset into Databricks.
- Checking the structure and data types.
- Preparing transaction dates, times and unit prices for analysis.

### 2. Data Transformation Using SQL

I created an analytical table called `sales_analytics` to make the dataset more suitable for business analysis.

The transformations included:

- Calculating total transaction amount using unit price multiplied by transaction quantity.
- Extracting year, month and month name from transaction dates.
- Extracting transaction hour and day of the week.
- Creating three-hour transaction time buckets.
- Preparing fields for product, location and time-based analysis.

**Revenue calculation:**

`total_amount = unit_price * transaction_qty`

**Time categorisation:**

Transactions were grouped into five main three-hour intervals:

| Time bucket | Period |
|---|---|
| Early Morning | 06:00–08:59 |
| Late Morning | 09:00–11:59 |
| Early Afternoon | 12:00–14:59 |
| Late Afternoon | 15:00–17:59 |
| Evening | 18:00–20:59 |

### 3. Business Analysis

SQL queries were developed to investigate:

- Overall sales KPIs.
- Revenue and units sold by product category.
- Revenue and units sold by product type.
- Product performance by individual product detail.
- Sales performance by three-hour time intervals.
- Product performance across time intervals.
- Revenue contribution by store location.
- Sales performance by day of the week.
- Monthly revenue trends.
- Month-over-month revenue growth.

Window functions, aggregations, CASE statements and common table expressions were used to support the analysis.

### 4. Data Visualisation

The processed analytical results were used to create dashboards and visual summaries in Excel and Data Studio.

The visualisations included:
- Overall sales KPI cards.
- Revenue contribution by store location.
- Monthly sales trends.
- Revenue and units sold by product category.
- Sales trends by three-hour time buckets.
- Revenue rankings by product type.
- Interactive filtering by store location, day, category and time interval.

## Key Findings

### 1. Overall Sales Performance

The analysis identified the following overall performance indicators:

| KPI | Result |
|---|---:|
| Total Revenue | 698.81K |
| Total Units Sold | 214.47K |
| Total Transactions | 149,116 |

*Figures are rounded where appropriate.*

### 2. Product Performance

Barista Espresso was the highest revenue-generating product type, contributing approximately 91,406.20 in revenue.

Other strong performers included:

| Product | Revenue |
|---|---:|
| Barista Espresso | 91,406.20 |
| Brewed Chai Tea | 77,081.95 |
| Hot Chocolate | 72,416.00 |
| Gourmet Brewed Coffee | 70,034.60 |

These findings highlight the importance of understanding which products contribute most to overall revenue.

### 3. Sales Performance by Time

Late Morning (09:00–11:59) was identified as the strongest sales period.

This provides an opportunity for management to focus on product availability, staffing and operational efficiency during peak trading hours.

### 4. Store Location Performance

Revenue contribution was relatively evenly distributed across the three locations:

- Hell's Kitchen: 33.8%.
- Astoria: 33.2%.
- Lower Manhattan: 32.9%.

This suggests that all three locations contribute meaningfully to overall business performance.

## Business Recommendations

Based on the findings, the following recommendations were identified:

1. **Product availability:** Prioritise stock availability for high-revenue products, particularly Barista Espresso.
2. **Targeted promotions:** Introduce promotions during slower trading periods to encourage additional sales.
3. **Peak-period planning:** Optimise staffing and inventory during the late-morning peak.
4. **Product monitoring:** Regularly review product performance to identify opportunities for improvement.
5. **Store performance:** Continue monitoring revenue and sales volume across all three locations.
6. **Reporting automation:** Introduce automated sales reporting to help management monitor performance consistently.

## Project Deliverables

The repository contains the following project materials:

- `Bright Coffee Shop Data Analysis Code.sql` – SQL transformations and business analysis.
- `Bright Coffee Shop Data Analysis Pivot & Dashboard Excel.xlsx` – Excel analysis, pivot tables and dashboard.
- `Data Studio Bright Coffee Shop Performance Dashboard.pdf` – Dashboard export.
- `README.md` – Project overview, methodology and findings.
- `PowerPoint Presentation.pptx` – Project presentation.
- `Miro Planning.png` – Data flow and project planning diagram, where included.

## Skills Demonstrated

Through this project, I demonstrated:

- SQL querying and data aggregation.
- Data transformation using Databricks.
- Creating analytical tables.
- Working with date and time functions.
- Using CASE statements and window functions.
- Business performance analysis.
- KPI development.
- Data visualisation and dashboard creation.
- Communicating findings and business recommendations.

## Conclusion

This project demonstrates how SQL and data visualisation can be used to transform raw retail transactions into meaningful business information.

By analysing product performance, trading periods and store locations, the project identified opportunities to improve product planning, sales performance and operational decision-making.

The experience strengthened my understanding of how data analytics supports real business decisions, from preparing raw data to communicating insights through dashboards.

---

**Project:** Bright Coffee Shop Sales Analysis

**Role:** Junior Data Analyst / Data Analytics Portfolio Project

**Technologies:** SQL | Databricks | Microsoft Excel | Data Studio

# Dashboard Links
- Data Studio https://datastudio.google.com/s/oOMg6ESssdM
- Databricks https://dbc-d91ada9f-3156.cloud.databricks.com/dashboardsv3/01f1a3b4f8881e6f98c6ddcaf8f67a7e/published?o=7474659081296765
