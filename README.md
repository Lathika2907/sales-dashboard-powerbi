# Sales Performance Dashboard (Power BI)

**Goal:** Build a dashboard tracking revenue, units sold, top categories and regional performance, with MoM growth and AOV.

## Data
5,000 ecommerce orders (12 columns): order date, customer, category, region, quantity, price, discount, payment method, delivery days, rating, revenue.

## Approach
- Cleaned and profiled data in Power Query (nulls, duplicates, date format, data types)
- Built a Calendar table and one-to-many relationship
- Wrote DAX measures: Total Revenue, Units Sold, Total Orders, AOV, MoM Growth %
- Built an interactive dashboard with slicers for year, region, category and payment method

## Key Insights
- Total revenue 5.11M, AOV 1.02K
- Electronics drives about 36% of revenue
- West leads, East is lowest
- Card is 45.4% of orders
- Revenue is volatile month to month (May 2022 +35%, June -28%)

## Limitations
Dates are synthetic (2022 to 2035) and there is no cost data, so profit cannot be measured.

## Files
- `Sales_Dashboard.pbix`: Power BI file
- `Sales_Dashboard.pdf`: dashboard and insights summary
- `ecommerce_sales_analytics_5000-selected-columns raw.csv`: raw dataset

## Tools
Power BI, Power Query, DAX
