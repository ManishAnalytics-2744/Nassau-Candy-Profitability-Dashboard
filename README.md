# Nassau Candy Profitability Performance Analysis

## Project Overview

This project simulates a real world analytics engagement for a fictional UK based and home decor ecommerce brand, Nassau Candy's . The goal was to take raw, messy transactional data all the way through to a decision ready business intelligence dashboard, using the same workflow a data analyst would follow inside a real company: define the business problem first, clean and validate the data in SQL, build the analytical logic in Python, and deliver the insight through an interactive Power BI report.This dashboard evaluates revenue, gross profit, grossmargin, product profitability, cost distribution, anddivision-level performance to support better business decisions.

## My Thinking Process

Most portfolio projects start with a dataset and work backward to a question. I reversed that. I started by writing a **Business Requirements Document** before touching any data, forcing myself to define exactly what business decision this analysis needed to support. Every technical step after that traces back to one of the questions in that document.

I also deliberately chose a dataset that's less commonly used in existing tutorials ( Nassau Candy Distributor instead of the more saturated Olist dataset), and chose to genuinely clean the data rather than use a pre cleaned version, so this project includes real data quality problems: mixed date formats, invalid row types, duplicate value, and missing Product identifiers. Solving these is a large part of what this project actually demonstrates.

## Business Problem

The Nassau Candy wants to identify its most profitable products and improve the performance of products with low profit margins. Leadership currently has no structured view of product profitability and cost distribution, so pricing and product management decisions are reactive instead of better business decision.

## Business Questions Answered

- Which product lines are the most profitable, and how much do they contribute to total revenue and gross profit?
- Which products generate high sales but low profit margins, and which products are underperforming?
- How does gross margin vary across different products and divisions?
- How does profitability and cost distribution differ across divisions and geographic regions?
- What specific, actionable recommendations should the business implement to improve profitability, optimize costs, and reduce margin risk?

## Key Findings

- Chocolate is the highest revenue-generating division, contributing approximately $128K in total sales, making it the primary driver of business revenue
– Analysed $138K revenue and $91K profit (65.9% margin) across 15 products using rows of synthetic data.
– Found Chocolate drives ~93% of revenue, showing high dependence on one division.
– Found 5 Wonka Bars drive ~95% of profit (Pareto analysis), a key concentration risk.
– Flagged low-margin products, Lickable Wallpaper (50%) and Kazookles (7.7%), for price and cost review.
– Built a multipage dashboard with slicers, view toggles and a margin leaderboard.

## Key Business Insights

- Chocolate is the leading revenue-generating division,
  with approximately $128K in sales.
- Chocolate has the highest gross profit among divisions.
- The Other division has the lowest gross margin at 44.8%.
- Everlasting Gobstopper has an 80% gross margin.
- Kazookles has a 7.7% gross margin.

## Tools and Tech Stack

| Tool | Purpose in this project |
|---|---|
| SQL Server / SSMS | Data import, cleaning, deduplication, and exploratory querying on the full 10000+ row dataset |
| Jupyter Notebook | Interactive development environment for the Python analysis |
| Power BI Desktop | Three page interactive dashboard: executive summary and Analysis deep dive |
| DAX | Measures for Product counts, revenue totals, and average product value |

 ## Core Concepts Demonstrated

- Product Profitability Analysis — evaluating products based on sales, gross profit, gross margin, and profit per unit to identify the most and least profitable products.
- Division-Level Performance Analysis — comparing revenue, cost, gross profit, and gross margin across different business divisions to identify underperforming divisions.
- Cost and Margin Diagnostics — analyzing the relationship between product cost and gross margin to identify cost-heavy and low-margin products.
- Profit Contribution Analysis — measuring the contribution of individual products and divisions to overall business profitability.
- Data Quality Handling — identifying and resolving inconsistent dates, incorrect data types, missing values, and duplicate records to ensure reliable analysis.
- DAX Calculations and KPI Development — creating business metrics such as Total Revenue, Gross Profit, Gross Margin Percentage, Total Cost, and Profit Per Unit.
- slicers, bookmark based toggles, and a multi page navigation structure inside Power BI

## Key Performance Indicators

| KPI | Value |
|-----|-------|
| Total Revenue | $138K |
| Gross Profit | $91K |
| Gross Margin | 65.9% |
| Total Units Sold | 38K |
| Profit Per Unit | $2.42 |

## Dashboard Features

### 1. Business Overview – Division

- Division-wise revenue and gross profit
- Gross margin comparison
- Total cost and profit per unit
- Interactive date and division filters

![Division Overview](screenshots/01_business_overview_division.png)

### 2. Business Overview – Product

- Product-level profitability analysis
- Product margin leaderboard
- Top 5 products by profit contribution
- Product-level sales and cost comparison

![Product Overview](screenshots/02_business_overview_product.png)

### 3. Business Analysis

- Product-wise cost vs. margin scatter plot
- Top 10 cost-heavy products
- Division-wise cost vs. gross profit comparison

![Business Analysis](screenshots/03_business_analysis_cost.png)
![Business Analysis](screenshots/03_business_analysis_profit.png)

## Business Recommendations

- Investigate the low gross margin of the Other division.
- Review pricing and costs for low-margin products.
- Prioritize profitable products while monitoring
  sales volume and customer demand.
- Review cost-heavy products to identify opportunities
  for cost optimization.


## Project Structure

- dashboard/ – Power BI project file
- screenshots/ – Dashboard preview images
- data/ – Raw and datasets

## How to Use This Project

1. Download the repository.
2. Open the dashboard folder.
3. Open the .pbix file in Power BI Desktop.
4. Explore the dashboard using interactive slicers.

## Author
Manish Yadav
Data Analyst
 
Skills: Excel | SQL | Power BI | Tableau | Python
