# E-Commerce Database Management System

## Project Description
This project is an E-Commerce Database Management System developed using MySQL. It manages customer details, orders, products, order items, and payment information. SQL queries are used to retrieve related data, analyze customer spending, calculate product sales, and generate business reports using different types of JOIN operations and subqueries.

## Technologies Used
- MySQL
- SQL

## Database Details
**Database Name:** `ECommerceDB`

## Tables Created

1. **Customer** – Stores customer ID, name, email, and city.
2. **Orders** – Stores order ID, customer ID, order date, total amount, and order status.
3. **Product** – Stores product ID, product name, price, and category ID.
4. **Order_Items** – Stores order items, product IDs, order IDs, and quantities.
5. **Payment** – Stores payment ID, order ID, payment mode, and payment status.

## Project Steps
1. Create the `ECommerceDB` database.
2. Create Customer, Orders, Product, Order_Items, and Payment tables.
3. Insert sample customer, order, product, order-item, and payment records.
4. Display customer details along with their orders using INNER JOIN.
5. Retrieve order and payment details.
6. Display customer names, product names, and purchased quantities.
7. Retrieve all customers and their orders using LEFT JOIN.
8. Find customers who have not placed any orders.
9. Display products and their order quantities.
10. Retrieve order details using RIGHT JOIN.
11. Display orders without matching customer records.
12. Retrieve payment information using RIGHT JOIN.
13. Generate a complete report containing customer, product, order, and payment details.
14. Retrieve products purchased by a specific customer.
15. Calculate total spending for each customer.
16. Count the total orders placed by each customer.
17. Find the latest order placed by each customer using a subquery.
18. Display customer order history.
19. Calculate product-wise quantity sold and total revenue.
20. Analyze payment transactions by payment mode.
21. Sort customers based on total spending.
22. Sort customers based on the number of orders.
23. Find the highest-spending customer.

## SQL Concepts Used
- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- WHERE
- GROUP BY
- ORDER BY
- Subqueries
- Aggregate Functions
- SUM()
- COUNT()
- MAX()
- CASE WHEN
- IS NULL
- LIMIT
- Primary Key
- Foreign Key

## How to Run
1. Open MySQL Workbench or any MySQL-compatible SQL editor.
2. Open the `Code-8.sql` file.
3. Execute the complete SQL script.
4. View the output of the JOIN queries and business analysis reports.

## Conclusion
This project demonstrates how SQL can be used to manage e-commerce data and generate useful business reports. It provides practical experience with different JOIN operations, subqueries, aggregate functions, and data analysis techniques.
