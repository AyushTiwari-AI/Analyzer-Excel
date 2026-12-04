📊 Sales Performance & Data Analysis Dashboard
An interactive Excel-based sales analytics project designed to turn raw order records into meaningful business insights. The workbook brings together sales performance, customer analysis, regional/category reporting, monthly growth, what-if analysis, and descriptive statistics in one place.
✨ Project Overview
This project analyzes 200 sales records across 30 unique customers from 10 Apr 2024 to 07 Apr 2025. It uses Excel formulas, summary tables, conditional formatting, and dashboard-style reporting to help understand business performance.
🎯 Key Performance Indicators
Metric	Result
Total Sales	$195,217.76
Total Profit	$68,287.01
Profit Margin	34.98%
Total Quantity Sold	1,999
Total Orders / Records	200
Unique Customers	30


📁 Workbook Structure
The Excel workbook contains 7 worksheets:
Sheet	Description
DASHBOARD	Main sales performance dashboard with KPI cards and top-performing customer, product category, and region.
DATA	Source dataset containing customer, region, product, sales, quantity, discount, order date, profit, purchase total, timestamp, and order month fields.
HIGH VALUE CUSTOMERS	Top 10 customers ranked by total purchase, alongside a full customer-level summary and high-value status.
SALES SUMMARY	Pivot-style sales summary by region and product category, including grand totals.
MONTHLY GROWTH	Month-wise sales and order counts, with growth compared against the previous month.
WHAT IF	Scenario analysis to estimate how changes in discount and sales volume may affect total profit.
STATISTICS	Descriptive statistics, regression-related analysis, and a profit-per-order histogram.


🔎 Dataset Details
The DATA sheet includes these fields:
- CUSTOMER_ID – Unique customer identifier.
- CUSTOMER_NAME – Customer name.
- REGION – Sales region.
- PRODUCT_CATEGORY – Product category.
- SALES – Sales amount for the order.
- QUANTITY – Quantity sold.
- DISCOUNT – Discount applied.
- ORDER_DATE – Date of the order.
- PROFIT – Profit earned from the order.
- TOTAL_PURCHASE – Customer's total purchase value.
- TIMESTAMP – Workbook refresh timestamp.
- ORDER_MONTH – Month grouping used for monthly analysis.
Regions: Central, East, North, South, West
Product categories: Books, Clothing, Electronics, Furniture, Office Supplies
📈 Main Analysis & Features
1. Sales Performance Dashboard
- Displays total sales, total profit, profit margin, quantity, and order count.
- Highlights the top customer, top product category, and top region by sales.
- Shows the reporting period and last-refresh information.
2. High-Value Customer Analysis
- Ranks the top 10 customers by total purchase.
- Shows customer ID, number of orders, total purchase, total profit, and share of total sales.
- Includes a full customer list with a high-value customer status.
3. Regional & Product Category Analysis
- Compares sales across regions and product categories.
- Includes row totals, category totals, and a grand total.
- Helps identify stronger and weaker sales segments.
4. Monthly Sales Growth
- Tracks monthly sales and order volume.
- Calculates growth against the previous month.
- Uses visual indicators to make increases and decreases easier to spot.
5. What-If Discount Analysis
- Allows the user to change the discount adjustment and assumed volume change.
- Recalculates the projected sales/profit impact using the workbook's scenario formulas.
- Yellow cells are the intended input cells; other results update from those inputs.
6. Statistics & Distribution
- Provides descriptive statistics for profit and sales.
- Includes a histogram showing the frequency distribution of profit per order.
- Includes regression-related analysis in the worksheet.
🧮 Excel Concepts Used
The workbook demonstrates practical spreadsheet analysis techniques, including:
- SUMIF / SUMIFS for conditional totals.
- LARGE to identify high-value customers.
- INDEX and MATCH to return customer details for ranked results.
- Date-based grouping for monthly reporting.
- Percentage growth calculations.
- Conditional formatting for highlighting important records.
- Formula-driven KPI and summary reporting.
- What-if scenario inputs and recalculation.
🚀 How to Use
1. Open the Excel workbook.
2. Go to the DASHBOARD sheet for the overall business summary.
3. Explore SALES SUMMARY to compare regions and product categories.
4. Open HIGH VALUE CUSTOMERS to review the top customers.
5. Check MONTHLY GROWTH to understand monthly performance.
6. In WHAT IF, edit the yellow input cells to test a different discount or volume assumption.
7. Visit STATISTICS for the statistical analysis.
8. Update or replace records in DATA when using the workbook with a new dataset, while keeping the expected column structure.
Note: The TIMESTAMP field uses NOW() and refreshes when the workbook recalculates. The dashboard and analysis depend on the source data and workbook formulas.

🛠️ Tools & Technologies
- Microsoft Excel
- Excel formulas and functions
- Conditional Formatting
- Dashboard and summary-table design
- Descriptive and business data analysis
💡 Project Objective
The objective of this project is to demonstrate how raw sales data can be organized, analyzed, and presented through Excel to support better business understanding and data-driven decisions.
Project: Sales Performance & Data Analysis Dashboard
File: ANALYZER_excel.xlsx
Documentation: README.md
