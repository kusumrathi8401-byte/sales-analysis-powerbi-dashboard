# Project Report: Ecommerce Sales Analysis Dashboard

## 1. Executive Summary
This project analyzes ecommerce order transactions to evaluate overall sales performance, profitability, year-over-year (YoY) growth, customer segments, and regional distribution using **Power BI** and **Microsoft Excel**.

## 2. Dataset & Schema
The primary dataset resides in `Ecommerce Sales Analysis.xlsx` (`Data` sheet, ~9,995 rows):

- **Order & Shipping:** `Row ID`, `Order ID`, `Year`, `Order Date`, `Ship Date`, `Ship Mode`
- **Customer:** `Customer ID`, `Customer Name`, `Segment`
- **Geography:** `Country`, `City`, `State`, `Postal Code`, `Region`
- **Product:** `Product ID`

Supporting pivot/chart tabs in the Excel workbook include `Sum monthly`, `Combo Chart`, `Waterfall Chart`, `Pie Chart`, `Map Chart`, `Top 5 Customers`, `KPI`, and `KPI YOY`.

## 3. Key Performance Indicators (KPIs)
- **Total Sales** (`Sum of Sales`)
- **Total Profit** (`Sum of Profit`)
- **Total Quantity** (`Sum of Quantity`)
- **Order Count** (`Count of Order ID`)
- **Profit Margin** (`Sum of Profit Margin`)
- **Year-over-Year (YoY) Comparison** across core KPIs

## 4. Analytical Views
- **Monthly Sales & Profit Trends:** Combo and monthly trend comparisons (`Sum monthly`, `Combo Chart`).
- **Profit Breakdown:** Category-level profit contribution (`Waterfall Chart`).
- **Geographic Distribution:** State-level sales mapping (`Map Chart`).
- **Customer Insights:** Top 5 customers by sales (`Top 5 Customers`) and segment distribution (`Pie Chart`).

## 5. Tools Used
- **Power BI Desktop** (`Sales_analysis.pbix`)
- **Microsoft Excel** (`Ecommerce Sales Analysis.xlsx`)
