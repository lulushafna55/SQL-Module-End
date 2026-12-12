# SQL-Module-End

# E-Commerce Customer Churn Analysis

## Project Overview

This project focuses on analyzing customer churn in an e-commerce business using SQL and MySQL Workbench.

The main objective is to understand customer behavior, identify churn patterns, and generate useful insights that can help businesses improve customer retention.

## Tools Used
- MySQL
- MySQL Workbench
- SQL

## Project Tasks

### 1. Data Cleaning
- Handled missing values using Mean Imputation.
- Handled missing values using Mode Imputation.
- Identified and removed outliers from the `WarehouseToHome` column.
- Deleted records where `WarehouseToHome` values were greater than 100.
- Standardized inconsistent values in customer data.
- Updated payment mode values for consistency.

### 2. Data Transformation
- Renamed columns for better readability.
- Created a new column `ComplaintReceived` using the `Complain` column.
- Created a new column `ChurnStatus` using the `Churn` column.
- Dropped the original `Churn` and `Complain` columns.

### 3. Data Exploration and Analysis
Performed SQL queries to analyze:

- Churned and active customer counts.
- Average tenure and total cashback of churned customers.
- Percentage of churned customers who complained.
- City tier with the highest number of churned customers.
- Most preferred payment mode among active customers.
- Total order amount hike based on marital status and login device.
- Average registered devices among UPI users.
- City tier with the highest number of customers.
- Coupon usage based on gender.
- Customer count and maximum app usage hours by order category.
- Total order count based on payment mode and satisfaction score.
- Average satisfaction score of customers who complained.
- Preferred order categories based on coupon usage.
- Top 3 categories based on average cashback.
- Payment mode analysis based on tenure and order count.
- Customer distance categorization and churn status breakdown.
- Customer order details based on marital status, city tier and average order count.

### 4. Customer Returns Analysis
- Created a new table named `customer_returns`.
- Inserted customer return details.
- Used JOIN operations to combine customer and return information.
- Retrieved return details of customers who churned and submitted complaints.

## SQL Concepts Practiced

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- HAVING
- COUNT()
- SUM()
- AVG()
- MAX()
- CASE WHEN
- UPDATE
- DELETE
- ALTER TABLE
- CREATE TABLE
- INSERT INTO
- Subqueries
- JOIN

## Conclusion

Through this project, I gained practical experience in SQL data cleaning, data transformation, and data analysis using MySQL Workbench.

The project helped me understand how SQL can be used to clean real-world datasets, explore customer behavior, and extract meaningful business insights.

