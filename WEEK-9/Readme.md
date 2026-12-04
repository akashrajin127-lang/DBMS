# E-Commerce Sales Analysis and Business Intelligence System

## Project Description
This project is an E-Commerce Sales Analysis System developed using MySQL. It analyzes customer orders, product sales, revenue, and category performance. SQL aggregate functions and JOIN operations are used to generate business reports and identify top customers, best-selling products, and highest-revenue categories.

## Technologies Used
- MySQL
- SQL

## Database Details
**Database Name:** `ECommerceDB`

## Tables Created
1. **Customer** – Stores customer ID, name, email, and city.
2. **Category** – Stores product category details.
3. **Orders** – Stores order ID, customer ID, order date, total amount, and order status.
4. **Product** – Stores product ID, product name, price, and category ID.
5. **Order_Items** – Stores order items, product IDs, order IDs, and quantities.

## Project Steps
1. Create the `ECommerceDB` database.
2. Create Customer, Category, Orders, Product, and Order_Items tables.
3. Insert sample customer, category, order, product, and order-item records.
4. Calculate the total number of orders.
5. Calculate total revenue and average order value.
6. Find the highest and lowest order amounts.
7. Calculate sales within a specific date range.
8. Analyze total orders, spending, and average spending for each customer.
9. Rank customers based on total spending.
10. Count orders placed by each customer.
11. Display the top five highest-spending customers.
12. Find the customer with the most orders.
13. Calculate the total quantity sold for each product.
14. Calculate product-wise revenue.
15. Identify products with the lowest sales quantities.
16. Calculate sales for each product category.
17. Find the total quantity sold in each category.
18. Identify the category generating the highest revenue.
19. Calculate the average product price for each category.
20. Generate an overall sales summary.
21. Display customer-wise order count and total spending.
22. Generate product-wise quantity and revenue reports.
23. Generate category-wise sales and revenue reports, including categories without sales.

## SQL Concepts Used
- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- INNER JOIN
- LEFT JOIN
- GROUP BY
- ORDER BY
- Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MAX()
- MIN()
- COALESCE()
- Subqueries
- LIMIT
- Foreign Key
- Primary Key

## How to Run
1. Open MySQL Workbench or any MySQL-compatible SQL editor.
2. Open the `Code-9.sql` file.
3. Execute the complete SQL script.
4. View the output of the sales analysis and business reports.

## Conclusion
This project demonstrates how SQL can be used to analyze e-commerce sales data and generate meaningful business reports. It provides practical experience with aggregate functions, JOIN operations, grouping, sorting, and revenue analysis.
