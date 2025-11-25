## 🍕 SQL Analysis of Pizza Sales Dataset
Data Analytics Project | MySQL Workbench | SQL Querying
# 📌 Overview

This project provides a complete data-driven analysis of a pizza store’s sales performance using advanced SQL techniques.
Using real relational tables—orders, order_details, pizzas, and pizza_types the objective is to discover sales trends, revenue patterns, customer preferences, and operational insights crucial for business decision-making.
All queries, visuals, and insights come directly from the uploaded report: SQL Analysis of Pizza Sales.pdf. 

# 🎯 Objectives

Analyze total order volume, revenue, and sales distribution.

Identify best-selling pizzas, high-value menu items, and customer preferences.

Explore category-level performance and hourly demand patterns.

Apply SQL techniques such as JOINs, GROUP BY, Aggregation, and Window Functions.

Generate actionable insights to improve menu engineering and operational planning.

# 📂 Dataset Structure
Table Name	Description
orders	Stores order timestamps & unique order IDs
order_details	Contains pizza quantities per order
pizzas	Includes pizza prices & sizes
pizza_types	Contains category & pizza names

Dataset visuals and examples appear across pages 1–16 of the report. 

## 📊 Key Analyses Performed
1️⃣ Total Order Volume

Determines total customer demand and business throughput. (Page 3) 

SQL Analysis of Pizza Sales.pdf

2️⃣ Total Revenue Generated

Calculates total gross revenue using quantity × price. (Page 4) 

SQL Analysis of Pizza Sales.pdf

3️⃣ Highest-Priced Pizza

Identifies the most premium pizza on the menu. (Page 5) 

SQL Analysis of Pizza Sales.pdf

4️⃣ Most Common Pizza Size

Helps optimize inventory for dough, boxes, and preparation. (Page 6) 

SQL Analysis of Pizza Sales.pdf

5️⃣ Top 5 Best Selling Pizzas

Highlights best-performing pizzas by total quantity sold. (Page 7) 

SQL Analysis of Pizza Sales.pdf

6️⃣ Category Performance

Compares sales between Veggie, Meat, Chicken, and Supreme categories. (Page 8) 

SQL Analysis of Pizza Sales.pdf

7️⃣ Peak Hour Analysis

Determines busiest hours for staffing and scheduling. (Page 9) 

SQL Analysis of Pizza Sales.pdf

8️⃣ Menu Diversity

Counts unique pizzas within each category. (Page 10) 

SQL Analysis of Pizza Sales.pdf

9️⃣ Daily Order Average

Useful for predicting daily ingredient and dough requirements. (Page 11) 

SQL Analysis of Pizza Sales.pdf

🔟 Top Revenue-Generating Pizzas

Ranks pizzas by revenue contribution, not quantity. (Page 12) 

SQL Analysis of Pizza Sales.pdf

1️⃣1️⃣ Revenue Share %

Shows category-wise contribution to total revenue. (Page 13) 

SQL Analysis of Pizza Sales.pdf

1️⃣2️⃣ Cumulative Revenue Over Time

Uses window functions to visualize revenue growth. (Page 14) 

SQL Analysis of Pizza Sales.pdf

1️⃣3️⃣ Category Champions (Top 3 in Each Category)

Ranks top pizzas in every category using RANK(). (Page 15) 

SQL Analysis of Pizza Sales.pdf

🛠️ SQL Techniques Used

INNER JOIN, LEFT JOIN

GROUP BY with SUM, COUNT, AVG

Window Functions: RANK(), OVER()

Subqueries / Nested SELECTs

Ordering & Ranking

Time Extraction (HOUR(), DATE())

## 📈 Key Business Insights

Peak hours require additional staffing & resource allocation.

Medium-sized pizzas are the most commonly ordered.

A small group of pizzas drives the majority of revenue and sales volume.

Veggie & Meat categories are the primary revenue drivers.

Revenue shows an upward trajectory with clear high-performance time periods.

## 🚀 How to Run This Project

Import the pizza sales database into MySQL Workbench.

Open and execute each SQL query file in the repository.

Review outputs in Workbench or export to CSV for visualization.

(Optional) Use Power BI/Tableau to build dashboards from exported results.

## 👨‍💻 Author

Rajan Prasad


