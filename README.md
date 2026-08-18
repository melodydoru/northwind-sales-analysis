# Northwind Sales Performance Analysis

## Project overview

This Excel portfolio project analyzes the Northwind sample database to evaluate sales performance, customer value, product categories, employee results, shipping performance, freight costs, discounts, and inventory risk.

The analysis covers orders from **July 1996 through May 6, 1998**. May 1998 is a partial month.

![Northwind Sales Performance Dashboard](dashboard-preview.png)

## Business objectives

The project was designed to answer the following questions:

1. How did net sales change over time?
2. Which customers generated the highest net sales?
3. Which product categories generated the strongest sales, and how much was discounted?
4. Which employees generated the highest net sales?
5. What proportion of orders shipped on time?
6. Which shippers handled the most orders, and what was their average freight charge?
7. Which active products require restocking?

## Tools and techniques

- Microsoft Excel
- Power Query for data import, cleaning, type correction, and validation
- Power Pivot and the Excel Data Model
- Table relationships across orders, order details, customers, products, categories, employees, and shippers
- PivotTables and PivotCharts
- Calculated sales and discount metrics
- Interactive Order Date timeline connected to dashboard reports
- Dynamic KPI and inventory alert formulas

## Data workflow

1. Preserved the original CSV files in the `raw` folder.
2. Used a corrected Orders source file where required.
3. Cleaned and standardized the data with Power Query.
4. Loaded the final tables into the Excel Data Model.
5. Created relationships between the Northwind tables.
6. Built PivotTables to answer the business questions.
7. Designed an interactive Excel dashboard with KPIs, charts, a timeline, and an inventory alert.

## Dashboard KPIs

| KPI | Result |
|---|---:|
| Total Net Sales | $1,265,793 |
| Total Orders | 830 |
| On-Time Shipping | 93.0% |
| Overall Discount Rate | 6.5% |

## Key findings

- **QUICK-Stop** was the highest-value customer, generating **$110,277** in net sales. Ernst Handel and Save-a-lot Markets followed closely.
- **Beverages** generated the highest category net sales, followed by Dairy Products.
- **Margaret Peacock** led employee performance with **$232,891** in net sales, followed by Janet Leverling and Nancy Davolio.
- **United Package** handled the most orders (**326**) and had the highest average freight charge (**$86.64**).
- **Speedy Express** handled the fewest orders (**249**) and had the lowest average freight charge (**$65.00**).
- **93.0%** of orders shipped on time, while 4.5% were late and 2.5% were not shipped or had unknown status.
- **Nord-Ost Matjeshering** was the only active product requiring immediate restocking: 10 units in stock, a reorder level of 15, and no units on order.
- Freight differences may reflect shipment size, weight, or destination and should not be interpreted as shipper efficiency without additional analysis.

## Interactive dashboard

The Order Date timeline filters all dashboard KPIs and charts by year. The inventory alert remains unchanged because it represents a current inventory snapshot rather than historical order activity.

## Project files

```text
Northwind-Sales-Analysis/
|-- Northwind_Sales_Analysis.xlsx
|-- dashboard-preview.png
|-- dashboard-preview.pdf
|-- README.md
`-- Data/
    |-- raw/
    `-- cleaned/
        `-- Orders_corrected.csv
```

## Viewing and refreshing the workbook

Open `Northwind_Sales_Analysis.xlsx` in the desktop version of Microsoft Excel for full PivotTable, Data Model, and timeline functionality.

The workbook contains the loaded analysis results. To refresh the queries on another computer, update each Power Query Source step to the corresponding file in the local `Data/raw` or `Data/cleaned` folder, then select **Data > Refresh All**.

## Skills demonstrated

This project demonstrates data cleaning, relational data modeling, business-question development, KPI selection, PivotTable analysis, dashboard design, interactive filtering, data validation, and communication of actionable findings.
