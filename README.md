# Internship-Task7
# Task 7 – Basic Sales Summary using SQLite & Python

## Objective
To use SQL inside Python to retrieve basic sales information (total quantity sold and total revenue) from a small SQLite database and visualize the results using a bar chart.

## Tools Used
- Python
- sqlite3 (built-in SQLite database)
- matplotlib

## Database Details
Database Name: sales_data.db  
Table Name: sales  
Columns:
- product (TEXT)
- quantity (INTEGER)
- price (REAL)

## SQL Queries Used
Product-wise Sales Summary
SELECT product,
       SUM(quantity) AS total_quantity,
       SUM(quantity * price) AS total_revenue
FROM sales
GROUP BY product;
Purpose:
- Calculates total quantity sold per product
- Calculates total revenue per product
- Uses GROUP BY to aggregate data

##Overall Sales Summary
SELECT SUM(quantity) AS total_quantity,
       SUM(quantity * price) AS total_revenue
FROM sales;
Purpose:
- Calculates total quantity sold overall
- Calculates total revenue overall

##Output Generated
- Printed product-wise sales summary
- Printed overall sales summary
- Displayed a bar chart showing revenue by product
- Saved chart as: sales_chart.png

Key Concepts Practiced
- Connecting Python to SQLite using sqlite3
- Writing SQL queries with GROUP BY
- Performing aggregate calculations using SUM()
- Fetching SQL results using cursor.fetchall()
- Creating a simple bar chart using matplotlib

## Conclusion
This task demonstrates how SQL can be integrated inside Python to perform basic data analysis and visualization efficiently.
