Sales Performance Power BI Dashboard
Overview

An interactive Power BI dashboard that analyzes sales performance, customer concentration, order activity and country differences. It is built on a sample sales dataset of 2,823 order lines, covering 307 orders, 92 customers and 19 countries from January 2003 to May 2005.

Business Questions
How are sales changing over time?
Which product lines and countries bring in the most revenue?
How much does the business depend on its largest customers?
What share of orders has shipped?
How do countries compare on order value, deal size and product mix?
Dashboard Pages
1. Sales Performance Overview

The headline view of the business.

KPI cards for total sales, total orders, units sold and average order value
Sales trend over time, including sales against order count
Product line performance by month and by quarter
Sales by country
Filters for year, country and order status
2. Customer and Order Activity

Looks at who is buying and what happens to orders.

KPI cards for shipped order rate, large deal share, top 3 customer share and top 20% customer share
Sales by deal size and order status breakdown
Customer treemap by sales
Product scatter chart comparing units sold with sales
Deal size mix within each product line
3. Sales Drivers

Uses Power BI's Key Influencers and Decomposition Tree visuals to break sales down by country, product line, customer and deal size, alongside a sales trend.

4. Country Comparison

A side-by-side view of countries: total sales, orders, customers, orders per customer, average order value, price as a percentage of MSRP, large deal share, top customer share, 2004 vs 2003 growth, product mix and deal size mix.

Key Findings

Sales figures include all order statuses.

Measure	Result
Total sales	$10.03 million
Total orders	307
Units sold	99,067
Average order value	about $32,680
Orders shipped	93.2%
Product lines: Classic Cars lead with 39.1% of sales, followed by Vintage Cars at 19.0%.
Countries: The USA contributes 36.2%, then Spain (12.1%) and France (11.1%).
Customers: The top 3 customers account for 17.6% of sales, and the top 20% account for 42.3%.
Deal size: Medium deals make up 60.7% of sales, small 26.3% and large 13.0%.
Seasonality: November was the strongest month in both 2003 and 2004.
Growth: Sales grew about 34% from 2003 to 2004. January to May 2005 was about 36% higher than the same months of 2004.
DAX Measures
Measure	What it shows
Total Sales, Total Orders, Units Sold	Core volume figures
Average Order Value	Total sales divided by distinct orders
Shipped Orders %	Share of orders with status Shipped
Orders per Customer	Repeat ordering
Top Customer, Top Customer Share	Largest account and its share of sales
Top 3 and Top 20% Customer Share	Revenue concentration
Large Deal Share	Share of sales from large deals
Price % of MSRP	Actual selling value compared with list price
Sales Mix %	Each product line's share of sales
Growth 2004 vs 2003	Year-over-year change

Tools
Power BI Desktop, DAX

Notes
2005 contains data only through May, so compare it with the same months of earlier years, not with full years.
