# Ecommerce Sales Analysis — Power BI & Excel Dashboard

An interactive **Ecommerce Sales Analysis** project combining a Power BI dashboard (`Sales_analysis.pbix`) and a structured Excel workbook (`Ecommerce Sales Analysis.xlsx`) to track sales, profit, order volume, customer segments, and geographic performance.

## Repository Contents

| File | Description |
| :--- | :--- |
| `Sales_analysis.pbix` | Power BI Desktop report file |
| `Ecommerce Sales Analysis.xlsx` | Source dataset (~9,995 rows) and supporting Excel analysis sheets |
| `PROJECT_REPORT.pdf` | Detailed project report covering data model, KPIs, and methodology |

## Dataset Overview

- **Source Sheet:** `Data` (~9,995 rows)
- **Key Columns:** `Row ID`, `Order ID`, `Year`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Customer Name`, `Segment`, `Country`, `City`, `State`, `Postal Code`, `Region`, `Product ID`
- **Supporting Analysis Sheets:** `Dashboard`, `Sum monthly`, `Combo Chart`, `Waterfall Chart`, `Pie Chart`, `Map Chart`, `Top 5 Customers`, `KPI`, `KPI YOY`

## How to Use

1. Clone this repository:
   ```bash
   git clone https://github.com/kusumrathi8401-byte/sales-analysis-powerbi-dashboard.git
   ```
2. Open `Sales_analysis.pbix` in **Power BI Desktop**.
3. If prompted to refresh data, point the data source path to your local copy of `Ecommerce Sales Analysis.xlsx`.
