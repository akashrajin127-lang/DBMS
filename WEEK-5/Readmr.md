# E-Commerce Payment Management System

## Project Description
This project is an E-Commerce Payment Management System developed using SQL. It manages customer order payments, stores transaction details, tracks payment statuses, and generates revenue reports based on payment information.

## Technologies Used
- MySQL
- SQL

## Database Details
**Database Name:** `EcommerceDB`

## Table Created

### Payment
Stores payment information for customer orders.

| Column Name | Data Type | Description |
|---|---|---|
| Payment_ID | VARCHAR(10) | Primary key |
| Order_ID | INT | Unique order ID and foreign key |
| Payment_Date | DATE | Date of payment |
| Payment_Mode | VARCHAR(30) | Payment method |
| Payment_Status | VARCHAR(20) | Success, Failed, or Pending |
| Transaction_Amount | DECIMAL(10,2) | Payment amount |

## Project Steps
1. Select the existing `EcommerceDB` database.
2. Create the Payment table with primary key, foreign key, UNIQUE, NOT NULL, and CHECK constraints.
3. Insert five payment records.
4. Update the payment status of a failed transaction.
5. Retrieve payment details using Order_ID.
6. Display successful and failed payments.
7. Count payments based on payment status.
8. Retrieve pending transactions.
9. Count transactions based on payment mode.
10. Calculate total revenue from successful payments.
11. Calculate revenue for each payment method.
12. Find the average transaction amount.
13. Display customer payment history using JOIN operations.

## SQL Concepts Used
- CREATE TABLE
- INSERT INTO
- UPDATE
- SELECT
- WHERE
- GROUP BY
- COUNT()
- SUM()
- AVG()
- INNER JOIN
- Primary Key
- Foreign Key
- UNIQUE Constraint
- NOT NULL Constraint
- CHECK Constraint

## How to Run
1. Open MySQL Workbench or any MySQL-compatible SQL editor.
2. Open the `Week(1).sql` file.
3. Make sure the `EcommerceDB` database and referenced `Orders` and `Customer` tables exist.
4. Execute the SQL statements.
5. View the results of the payment queries and reports.

## Conclusion
This project demonstrates how SQL can be used to manage e-commerce payment transactions, update payment statuses, retrieve customer payment history, and generate revenue reports using aggregate functions and JOIN operations.
