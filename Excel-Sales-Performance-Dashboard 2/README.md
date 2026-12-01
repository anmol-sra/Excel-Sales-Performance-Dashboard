# Excel Sales Performance Dashboard

## Project Overview

This project analyzes retail sales data using Microsoft Excel to identify trends in revenue, profitability, product performance, and regional sales.

![Sales Performance Dashboard](screenshots/interactive_dashboard.png)

## Tools Used

- Microsoft Excel
- Excel Tables
- PivotTables and PivotCharts
- Excel formulas
- Interactive slicers

## Dataset

- **Name:** Sample Superstore
- **Records:** 9,994
- **Columns:** 13
- **Dataset reference:** [Sample Superstore (Kaggle)](https://www.kaggle.com/datasets/roopacalistus/superstore) — matching public 13-column dataset; original download page not independently confirmed.

## Data Cleaning and Preparation

- Examined all 13 columns across 9,994 records.
- No missing or empty values were found.

### Duplicate Detection

- Compared all 13 original columns using Excel's **Remove Duplicates** feature.
- Excluded the generated Row ID and Duplicate Check columns from the comparison.
- Removed 17 identical records from the `Data_Cleaning` worksheet.
- Reduced the dataset from 9,994 to 9,977 records.
- Preserved a separate `Raw_Data` worksheet.
- Noted that identical records aren't necessarily errors without original transaction IDs.

![Duplicate Detection](screenshots/duplicate_removal.png)

## Dashboard

Developed an interactive Microsoft Excel dashboard to visualize retail sales performance and profitability.

The dashboard includes:

- **Three KPIs:** Total Sales Revenue, Total Profit, and Overall Profit Margin.
- **Six charts:** Sales and Profit by Region, Product Category, and Customer Segment.
- **Interactive Region Slicer:** Allows users to filter all six charts and three KPIs by geographic region.
- **Dynamic Calculations:** KPI values automatically update based on the selected region.

The dashboard uses Excel PivotTables, PivotCharts, formulas, and slicers to support interactive business performance analysis.

## Key Business Insights

### Overall Sales Performance

| Metric | Value |
|---|---:|
| Total Sales Revenue | \$2,296,195.59 |
| Total Profit | \$286,241.42 |
| Overall Profit Margin | 12.47% |

The company generated approximately \$2.30 million in revenue and \$286,241 in profit, resulting in an overall profit margin of 12.47%. The regional, category, and customer segment analyses below show which areas contribute most to these results.

### Regional Sales Analysis

Created a PivotTable and horizontal bar chart to compare total revenue across four regions.

| Region | Total Sales |
|---|---:|
| West | \$725,255.64 |
| East | \$678,435.20 |
| Central | \$500,782.85 |
| South | \$391,721.91 |

**Key Finding:** The West region generated the highest revenue, while the South generated the lowest. Comparing sales with profit also shows that higher sales do not always mean higher profits.

![Regional Sales Analysis](screenshots/regional_sales_analysis.png)

### Profitability by Region

Created a PivotTable and horizontal bar chart to compare profit across four regions.

| Region | Total Profit |
|---|---:|
| West | \$108,329.81 |
| East | \$91,506.31 |
| South | \$46,749.43 |
| Central | \$39,655.88 |

**Key Finding:** The West generated the highest profit, while Central earned the least despite generating more sales than South.

**Business Recommendation:** Investigate Central's discount levels and product-level profitability to identify opportunities to improve profit margins.

![Regional Profitability Analysis](screenshots/regional_profit_analysis.png)

### Product Category Sales Analysis

Created a PivotTable and column chart to compare sales across three product categories.

| Category | Total Sales |
|---|---:|
| Technology | \$836,154.03 |
| Furniture | \$741,306.31 |
| Office Supplies | \$718,735.24 |

**Key Finding:** Technology generated the highest revenue. Comparing the profitability results below helps determine which category performs best overall.

![Product Category Sales Analysis](screenshots/category_sales_analysis.png)

### Product Category Profitability Analysis

Created a PivotTable and column chart to compare total profit across three product categories.

| Category | Total Profit |
|---|---:|
| Technology | \$145,454.95 |
| Office Supplies | \$122,364.66 |
| Furniture | \$18,421.81 |

**Key Finding:** Technology generated the highest profit, while Furniture earned only \$18,421.81 despite generating over \$741,000 in sales. Furniture's profit margin was approximately 2.49%, compared with Technology's 17.40%.

**Business Recommendation:** Investigate Furniture's pricing, discount levels, and sub-category profitability to identify opportunities for improving profit margins.

![Product Category Profitability Analysis](screenshots/category_profit_analysis.png)

### Customer Segment Sales Analysis

Created a PivotTable and column chart to compare total sales revenue across three customer segments.

| Customer Segment | Total Sales |
|---|---:|
| Consumer | \$1,160,832.77 |
| Corporate | \$706,070.13 |
| Home Office | \$429,292.68 |

**Key Finding:** The Consumer segment generated the highest revenue, contributing approximately 50.6% of total sales. Corporate accounted for 30.7%, while Home Office contributed 18.7%.

![Customer Segment Sales Analysis](screenshots/customer_segment_sales.png)

### Customer Segment Profitability Analysis

Created a PivotTable and column chart to compare total profit across three customer segments.

| Customer Segment | Total Profit | Profit Margin |
|---|---:|---:|
| Consumer | \$134,007.44 | 11.54% |
| Corporate | \$91,954.98 | 13.02% |
| Home Office | \$60,279.00 | 14.04% |

**Key Finding:** Consumer generated the highest total profit at \$134,007.44. However, Home Office achieved the highest profit margin at approximately 14.04%, despite generating the lowest total sales.

**Business Recommendation:** Investigate opportunities to improve profitability within the Consumer segment while examining the product mix and purchasing patterns that contribute to Home Office's stronger profit margin.

![Customer Segment Profitability Analysis](screenshots/customer_segment_profit.png)

## How to Use the Dashboard

1. Open `Sales_Performance_Dashboard.xlsx` in Microsoft Excel.
2. Select the `Dashboard` worksheet.
3. Click a region in the **Region slicer** to filter the charts and KPI values.
4. Use **Clear Filter** to view the full dataset again.

## Project Files

- `Sales_Performance_Dashboard.xlsx` — Finished Excel workbook.
- `SampleSuperstore.csv` — Original sales dataset.
- `screenshots/` — Dashboard, charts, and data-cleaning screenshots.
- `README.md` — Project documentation and findings.
