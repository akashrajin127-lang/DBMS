# E-Commerce Product Review Management System

## Project Description
This project is an E-Commerce Product Review Management System developed using SQL. It manages customer reviews and product ratings. It allows users to insert, update, and delete reviews, retrieve customer feedback, calculate average product ratings, and identify highly rated products.

## Technologies Used
- MySQL
- SQL

## Database Details
**Database Name:** `EcommerceDB`

## Table Created

### Review
Stores customer reviews and ratings for products.

| Column Name | Data Type | Description |
|---|---|---|
| Review_ID | VARCHAR(10) | Primary key |
| Customer_ID | INT | Foreign key referencing Customer |
| Product_ID | INT | Foreign key referencing Product |
| Rating | INT | Product rating from 1 to 5 |
| Review_Text | VARCHAR(500) | Customer feedback |
| Review_Date | DATE | Date of review |

## Project Steps
1. Select the existing `EcommerceDB` database.
2. Create the Review table with primary key, foreign keys, NOT NULL, and CHECK constraints.
3. Insert seven customer review records.
4. Update the review text for a particular review.
5. Demonstrate how to delete a review.
6. Display all reviews for a particular product.
7. Display customer names along with their product reviews.
8. Find the product having the maximum number of reviews.
9. Display the five most recent customer reviews.
10. Retrieve reviews with ratings above 4.
11. Calculate the average rating for each product.
12. Count the number of reviews per product.
13. Display products ordered by their average ratings.
14. Find products with an average rating above 4.
15. Display the rating distribution.
16. Retrieve low-rated reviews with ratings of 2 or below.

## SQL Concepts Used
- CREATE TABLE
- INSERT INTO
- UPDATE
- DELETE
- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- COUNT()
- AVG()
- JOIN
- LIMIT
- Primary Key
- Foreign Key
- NOT NULL Constraint
- CHECK Constraint

## How to Run
1. Open MySQL Workbench or any MySQL-compatible SQL editor.
2. Open the `Code(1).sql` file.
3. Make sure the `EcommerceDB` database and referenced `Customer` and `Product` tables exist.
4. Execute the SQL statements.
5. View the results of the review and rating queries.

## Conclusion
This project demonstrates how SQL can be used to manage product reviews, analyze customer feedback, calculate average ratings, and identify highly rated products using SQL queries and aggregate functions.
