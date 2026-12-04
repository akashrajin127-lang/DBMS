# Week 4 – E-Commerce Database Management System

## Project Description
This project focuses on creating and managing an E-Commerce Database Management System using SQL. It includes creating tables, inserting records, applying primary and foreign key constraints, retrieving data using JOIN operations, performing aggregate functions, and updating records.

## Technologies Used
- SQL
- MySQL

## Database Details
**Database Name:** `ecommerce_db`

### Tables Created

1. **Customer**
   - Customer_ID
   - Customer_Name

2. **Product**
   - Product_ID
   - Product_Name
   - Price

3. **Orders**
   - Order_ID
   - Customer_ID
   - Order_Date
   - Total_Amount
   - Order_Status

4. **Order_Details**
   - Order_Detail_ID
   - Order_ID
   - Product_ID
   - Quantity
   - Price

## Project Steps

### 1. Database Creation
Created the database named `ecommerce_db` and selected it using the `USE` command.

### 2. Table Creation
Created four tables:
- Customer
- Product
- Orders
- Order_Details

Applied primary key and foreign key constraints to maintain relationships between tables.

### 3. Data Insertion
Inserted sample records into all four tables using the `INSERT INTO` statement.

### 4. Data Retrieval
Used `SELECT *` to display records from all tables.

### 5. Customer Order History
Used JOIN operations to retrieve customer names, order IDs, order dates, total amounts, and order statuses.

### 6. Complete Order Details
Joined Customer, Orders, Order_Details, and Product tables to display complete order information, including:
- Customer Name
- Order ID
- Product Name
- Quantity
- Price
- Subtotal
- Order Status

### 7. Aggregate Functions

**Total Sales**
- Used `SUM()` to calculate total sales.

**Product-wise Order Report**
- Used `COUNT()` to calculate the number of times products were ordered.
- Used `SUM()` to calculate total quantities sold.
- Used `GROUP BY` to group product records.

**Customer Purchase Analysis**
- Used `COUNT()` to calculate total orders.
- Used `SUM()` to calculate total spending.
- Used `AVG()` to calculate average order value.

### 8. Update Operations
Performed update operations using the `UPDATE` statement:
- Updated the order status of Order ID 5003 to Delivered.
- Updated the quantity of Order Detail ID 5 to 3.

Used SELECT statements to verify the updated records.

## SQL Concepts Used
- CREATE DATABASE
- USE
- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- NOT NULL
- CHECK Constraint
- INSERT INTO
- SELECT
- INNER JOIN
- LEFT JOIN
- SUM()
- COUNT()
- AVG()
- GROUP BY
- UPDATE
- WHERE

## How to Run the Project

1. Install MySQL or open MySQL Workbench.
2. Open the `WEEK-4.sql` file.
3. Execute the SQL statements.
4. View the created database and tables.
5. Execute the SELECT queries to view the results.
6. Check the updated order status and product quantity.

## Conclusion
This project demonstrates how SQL can be used to create and manage an E-Commerce Database Management System. It provides practical experience in table creation, data insertion, relational database management, JOIN operations, aggregate functions, and updating records.
