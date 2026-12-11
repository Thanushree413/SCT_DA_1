# SCT_DA_1 - Excel Sales Dashboard

**SkillCraft Technology | Data Analyst Internship | Task 01**

> **Data notice:** every record in this project is **SYNTHETIC demonstration data** (computer-generated, fixed random seed 2026). It follows the layout of the well-known "Sample Superstore" dataset but is **not real company data**. All findings describe this dataset only.

## Project overview
An interactive Excel sales dashboard built on a cleaned Superstore-style dataset (6,891 order lines, 3,146 orders, 01-Jan-2023 to 30-Nov-2026). The project covers data auditing and cleaning, a formula-driven dashboard, conditional formatting for high and low performers, and a written report.

## Internship task details
Create a professional Excel Sales Dashboard that visualises Total Sales, Profit by Category, Sales Trends over Time and high/low performers (conditional formatting), plus Total Profit, Total Orders, Sales by Region, Top 10 Products, Monthly Sales Analysis, Category-wise analysis, and (where supported) pivot tables, pivot charts and slicers.

## Dataset description
| File | Rows | Notes |
|---|---|---|
| `data/Superstore_Sales_Dataset.xlsx` | 6,985 | Raw, deliberately messy (preserved unchanged) |
| `data/Cleaned_Superstore_Data.xlsx` | 6,891 | Cleaned; includes Cleaning_Log and Rows_Removed |

20 columns: Row ID, Order ID, Order Date, Ship Date, Ship Mode, Customer ID, Customer Name, Segment, Country, City, State, Region, Product ID, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit.

Cleaning in brief: 70 duplicates removed; 24 rows with missing Sales/Profit removed; text dates and `$` sales converted; labels standardised; 26 sign errors fixed; 11 reversed date pairs swapped; 44 missing Discount/Quantity values estimated. Details and assumptions are in `Data_Cleaning_Summary.xlsx`.

## Tools used
Microsoft Excel (formulas, charts, conditional formatting, data validation) | Python (pandas, openpyxl) for auditing and building files | LibreOffice for recalculation | Git and GitHub.

## Features
- KPI tiles: Total Sales, Total Profit, Profit Margin, Total Orders, Average Order Value, Units Sold
- Dropdown filters: Year, Region, Category (all KPIs, tables and charts update)
- Charts: monthly sales trend, sales by calendar month, profit by category, sales by region, top 10 products
- Conditional formatting: data bars, red-yellow-green colour scales, arrow icons, High/Low performer labels, region x category heat maps
- 21,432 live formulas, 0 errors; values cross-checked against an independent pandas calculation

**Not included (honest limitation):** native PivotTables, PivotCharts and Slicers. The file was generated with Python, which cannot create them. Formula-driven equivalents are provided, and the `Guide` sheet explains how to add real ones in Excel in about 5 minutes (the Data sheet is already an Excel Table called `tblSales`).

## Project structure
```
SCT_DA_1/
|-- README.md
|-- Excel_Sales_Dashboard.xlsx      # the dashboard (Dashboard, Calc, Data, Guide sheets)
|-- Sales_Analysis_Report.docx      # full project report
|-- Data_Cleaning_Summary.xlsx      # reconciliation, cleaning log re-count, validation, assumptions
|-- data/
|   |-- Superstore_Sales_Dataset.xlsx
|   `-- Cleaned_Superstore_Data.xlsx
|-- screenshots/
|   `-- Dashboard_Screenshot.png
`-- docs/
    |-- GitHub_Upload_Guide.md
    `-- LinkedIn_Post.md
```

## How to use the dashboard
1. Download `Excel_Sales_Dashboard.xlsx` and open it in Microsoft Excel (Excel 2010 or later). If Excel shows Protected View, click **Enable Editing**.
2. On the **Dashboard** sheet use the three yellow dropdowns (Year, Region, Category). Choose **All** to reset.
3. Hover over charts for values. Green = high performer, red = low performer.
4. The **Calc** sheet shows the formulas behind each chart; **Data** holds the 6,891 cleaned rows; **Guide** explains everything.

## Key findings (synthetic data)
- Total sales **$2,894,126**, total profit **$275,385** (9.5% margin), **3,146** orders, average order **$920**.
- **Discounts drive losses:** lines with no discount earn a 20.2% margin; lines discounted above 20% lose $133,869 in total.
- **Furniture** margin is only 4.1%; **Tables** (-$22,709), **Machines** (-$19,248) and **Supplies** (-$3,991) lose money.
- **Office Supplies** is the most profitable category ($132,804, 16.2% margin); **Technology** sells the most ($1.16M).
- **Central** region margin is 5.1% versus 10-11% elsewhere.
- November and September are the strongest months; January-November sales grew from $574K (2023) to $715K (2026).

## Screenshots
![Dashboard](screenshots/Dashboard_Screenshot.png)

## Limitations
Synthetic data; 2026 is a partial year (to 30 Nov); 26 sign corrections and 44 estimated values rest on assumptions; no native pivots/slicers. See the report for details.

## Author
[Your Name] - SkillCraft Technology Data Analyst Intern
