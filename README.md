# E-Commerce Customer Churn Analysis (MySQL)

## Project Overview

This project explores customer churn patterns and purchasing behaviour in an e-commerce dataset using MySQL. It follows the assignment workflow: database setup, data cleaning, data transformation, exploratory analysis, and a customer-returns exercise.

The analysis examines customer churn status, tenure, cashback, complaints, city tier, payment preferences, order behaviour, app usage, coupon usage, satisfaction, and warehouse-to-home distance.

## Problem Statement

E-commerce businesses need to understand customer attrition to support customer satisfaction and long-term profitability. This project uses customer and transactional attributes to investigate churn patterns and identify behavioural measures that may be useful for further retention analysis.

## Objectives

- Impute missing numeric values using the mean or mode, as specified.
- Remove records where `WarehouseToHome` is greater than 100.
- Standardize device, product-category, and payment-mode labels.
- Rename columns and create `ComplaintReceived` and `ChurnStatus`.
- Answer the assignment's SQL analysis questions.
- Create and populate a `customer_returns` table and join it to customer data.

## Tools and Technologies

- **Database:** MySQL
- **IDE:** MySQL Workbench
- **Language:** SQL

## Repository Contents

| File | Description |
|---|---|
| `E-Commerce_Customer_Churn_Analysis_Corrected.sql` | Complete SQL script: database/table creation, source data, cleaning, transformation, and analysis queries. |
| `E-Commerce_Customer_Churn_Analysis_Documentation.docx` | Detailed project documentation. |
| `README.md` | Project overview and instructions. |

## Workflow

### 1. Database Setup

The SQL script creates the `ecomm` database and the `customer_churn` table, then loads the provided customer records.

### 2. Data Cleaning

**Mean imputation** is applied to:

- `WarehouseToHome`
- `HourSpendOnApp`
- `OrderAmountHikeFromlastYear`
- `DaySinceLastOrder`

**Mode imputation** is applied to:

- `Tenure`
- `CouponUsed`
- `OrderCount`

Additional cleaning:

- Delete rows where `WarehouseToHome > 100`.
- Replace `Phone` with `Mobile Phone` in `PreferredLoginDevice`.
- Replace `Mobile` with `Mobile Phone` in `PreferedOrderCat`.
- Replace `COD` with `Cash on Delivery` and `CC` with `Credit Card` in `PreferredPaymentMode`.

### 3. Data Transformation

- Rename `PreferedOrderCat` to `PreferredOrderCat`.
- Rename `HourSpendOnApp` to `HoursSpentOnApp`.
- Create `ComplaintReceived`: `Yes` when `Complain = 1`, otherwise `No`.
- Create `ChurnStatus`: `Churned` when `Churn = 1`, otherwise `Active`.
- Drop the original `Churn` and `Complain` columns after creating the new fields.

### 4. Exploratory Data Analysis

The SQL queries address:

1. Churned and active customer counts.
2. Average tenure and total cashback for churned customers.
3. Percentage of churned customers who complained.
4. City tier with the highest number of churned Laptop & Accessory customers.
5. Most preferred payment mode among active customers.
6. Total order-amount hike for single customers preferring Mobile Phone.
7. Average registered devices among UPI users.
8. City tier with the highest customer count.
9. Gender with the highest total coupon usage.
10. Customer count and maximum app hours by preferred order category.
11. Total order count for Credit Card customers with the maximum satisfaction score.
12. Average satisfaction score of customers who complained.
13. Preferred order categories among customers who used more than five coupons.
14. Top three preferred order categories by average cashback.
15. Payment modes with average tenure of 10 months and more than 500 total orders.
16. Warehouse-to-home distance categories with churn-status breakdown.
17. Order details for married City Tier 1 customers whose order count exceeds the overall average.
18. Create/populate `customer_returns` and retrieve return/customer details for customers who churned and complained.

## How to Run

1. Install and open **MySQL Workbench**.
2. Connect to your MySQL server.
3. Open `E-Commerce_Customer_Churn_Analysis_Corrected.sql`.
4. Read the warning below before running the script.
5. Execute the script from the beginning so the database and source table are created before subsequent steps.
6. Review the Action Output panel for errors and inspect the result grids for each analysis query.

### Important Database Warning

The script starts with:

```sql
DROP DATABASE IF EXISTS ecomm;
CREATE DATABASE ecomm;
```

Running the full script will permanently drop and recreate the existing `ecomm` database. Back up any existing database with that name before execution. Do not run the script against a database containing data you need to preserve.

## SQL Concepts Demonstrated

- Database and table creation
- `INSERT`, `UPDATE`, and `DELETE`
- `ALTER TABLE` and column renaming/dropping
- `WHERE`, `IS NULL`, and `IN`
- Aggregate functions: `COUNT()`, `AVG()`, `SUM()`, `MAX()`
- `GROUP BY`, `HAVING`, `ORDER BY`, and `LIMIT`
- Conditional logic using `CASE` and `IF()`
- Subqueries
- `INNER JOIN`

## Validation Checklist

- [ ] Mean-imputed fields have no remaining missing values where expected.
- [ ] Mode-imputed fields have no remaining missing values where expected.
- [ ] No records with `WarehouseToHome > 100` remain.
- [ ] Device, category, and payment labels are standardized.
- [ ] Renamed columns and new status columns exist.
- [ ] Original `Churn` and `Complain` columns are dropped after transformation.
- [ ] Each analysis query executes and returns an output consistent with its question.
- [ ] `customer_returns` contains the eight supplied records.
- [ ] The final join returns only matching customers who are both churned and have complained.

## Notes

- The assignment labels the Data Exploration and Analysis section as 17 marks, while its question list continues through Question 17 and then Question 18(a)/(b). The SQL script retains the numbering in the submitted solution.
- Question 15 applies the average-tenure and total-order conditions to each payment-mode group using `HAVING`.
- Question 17 currently selects `CustomerID`, `MaritalStatus`, `CityTier`, and `OrderCount`. Confirm whether your evaluator expects any additional order/customer fields.
- This repository describes the query logic; actual numeric findings should be taken from the result sets produced when the SQL is executed.

## Conclusion

The project demonstrates a complete introductory SQL workflow for preparing customer data and analysing churn-related behaviour. It combines data cleaning, transformation, aggregation, conditional logic, subqueries, and joins to address the assignment requirements.

---
**Project:** E-Commerce Customer Churn Analysis  
**Database:** `ecomm`  
**Main table:** `customer_churn`  
**Additional table:** `customer_returns`


## Detailed Explanation of SQL Code

This section explains the main SQL commands and query patterns used in the project. The complete executable statements are available in the `.sql` file; the snippets below are shortened examples to explain the logic.

### 1. Database and Table Setup

```sql
DROP DATABASE IF EXISTS ecomm;
CREATE DATABASE ecomm;
USE ecomm;
```

- `DROP DATABASE IF EXISTS ecomm` removes the existing `ecomm` database if it exists. This allows the script to rebuild the database from scratch.
- `CREATE DATABASE ecomm` creates the project database.
- `USE ecomm` selects that database for subsequent statements.

**Important:** Dropping the database deletes its existing tables and data. Back up anything important before running the full script.

```sql
CREATE TABLE customer_churn (
    CustomerID INT PRIMARY KEY,
    Churn BIT,
    Tenure INT,
    PreferredLoginDevice VARCHAR(20),
    CityTier INT
    -- remaining columns are defined in the SQL script
);
```

`CREATE TABLE` defines a new table. `INT` stores whole numbers, `BIT` stores bit values, and `VARCHAR(20)` stores text up to 20 characters. `PRIMARY KEY` makes `CustomerID` a unique, non-NULL identifier. The complete table definition is in the SQL script.

```sql
INSERT INTO customer_churn (CustomerID, Churn, Tenure, ...)
VALUES (50001, 1, 4, ...);
```

`INSERT INTO` adds rows to the table. The column list identifies the destination columns, and the values are supplied in the same order. `NULL` represents a missing value; it is not the same as zero.

### 2. Mean Imputation

Example pattern:

```sql
UPDATE customer_churn
SET WarehouseToHome = (
    SELECT avg_value
    FROM (
        SELECT ROUND(AVG(WarehouseToHome)) AS avg_value
        FROM customer_churn
    ) AS t
)
WHERE WarehouseToHome IS NULL;
```

- `UPDATE` modifies existing rows.
- `SET` specifies the value to write into the column.
- `AVG(WarehouseToHome)` calculates the average of available values. SQL aggregate `AVG()` ignores `NULL` values.
- `ROUND()` rounds the average to a whole number, as required by the assignment.
- `AS avg_value` gives the calculated column a readable alias.
- The inner `SELECT` is placed in the `FROM` clause as a derived table. MySQL requires a derived table to have an alias; here it is `t`.
- `WHERE WarehouseToHome IS NULL` ensures that only missing values are updated.

The same approach is used separately for `HourSpendOnApp`, `OrderAmountHikeFromlastYear`, and `DaySinceLastOrder`.

### 3. Mode Imputation

Example pattern:

```sql
UPDATE customer_churn
SET Tenure = (
    SELECT mode_value
    FROM (
        SELECT Tenure AS mode_value
        FROM customer_churn
        WHERE Tenure IS NOT NULL
        GROUP BY Tenure
        ORDER BY COUNT(*) DESC
        LIMIT 1
    ) AS t
)
WHERE Tenure IS NULL;
```

The mode is the most frequently occurring value.

- `IS NOT NULL` excludes missing values from the mode calculation.
- `GROUP BY Tenure` creates a group for each distinct tenure value.
- `COUNT(*)` counts the rows in each group.
- `ORDER BY COUNT(*) DESC` puts the most frequent value first.
- `LIMIT 1` returns the first (most frequent) value.
- The outer `UPDATE` fills only rows where `Tenure IS NULL`.

This pattern is also applied to `CouponUsed` and `OrderCount`. If multiple values tie for the highest frequency, the query does not specify a tie-breaker.

### 4. Outlier Removal

```sql
DELETE FROM customer_churn
WHERE WarehouseToHome > 100;
```

`DELETE FROM` removes rows. The `WHERE` condition restricts deletion to records where `WarehouseToHome` is greater than 100. The entire customer row is removed, not just the distance value.

### 5. Standardizing Text Values

```sql
UPDATE customer_churn
SET PreferredLoginDevice = 'Mobile Phone'
WHERE PreferredLoginDevice = 'Phone';
```

This updates only records whose login-device label is exactly `Phone`. The project applies the same type of update to convert `Mobile` to `Mobile Phone` in the preferred order category.

Payment labels are standardized with a conditional expression:

```sql
UPDATE customer_churn
SET PreferredPaymentMode = CASE
    WHEN PreferredPaymentMode = 'COD' THEN 'Cash on Delivery'
    WHEN PreferredPaymentMode = 'CC' THEN 'Credit Card'
    ELSE PreferredPaymentMode
END
WHERE PreferredPaymentMode IN ('COD', 'CC');
```

`CASE` checks conditions in order and returns the value for the first matching `WHEN`. `ELSE` retains other values. `IN` tests whether a value matches one of the listed options.

### 6. Renaming and Creating Columns

```sql
ALTER TABLE customer_churn
RENAME COLUMN PreferedOrderCat TO PreferredOrderCat;
```

`ALTER TABLE` changes a table's structure. `RENAME COLUMN` changes the column name without changing the stored values. The script also renames `HourSpendOnApp` to `HoursSpentOnApp`.

```sql
ALTER TABLE customer_churn
ADD COLUMN ComplaintReceived VARCHAR(3);

UPDATE customer_churn
SET ComplaintReceived = IF(Complain = 1, 'Yes', 'No');
```

`ADD COLUMN` adds a new field. MySQL's `IF(condition, value_if_true, value_if_false)` returns `Yes` when `Complain = 1`; otherwise it returns `No`.

```sql
ALTER TABLE customer_churn
ADD COLUMN ChurnStatus VARCHAR(7);

UPDATE customer_churn
SET ChurnStatus = IF(Churn = 1, 'Churned', 'Active');
```

This creates a readable churn label: `Churned` for a churn flag of 1, and `Active` otherwise.

```sql
ALTER TABLE customer_churn
DROP COLUMN Churn,
DROP COLUMN Complain;
```

`DROP COLUMN` removes the original fields after their information has been copied into the new readable columns. The new columns therefore preserve the information needed by later queries.

### 7. Understanding the Analysis Queries

The following explanations describe the purpose and logic of each analysis query in the submitted script.

| Question | SQL logic explained |
|---|---|
| 1. Churned and active customer counts | `GROUP BY ChurnStatus` forms one group per status. `COUNT(*)` counts rows in each group. |
| 2. Average tenure and total cashback for churned customers | `WHERE ChurnStatus = 'Churned'` filters the records. `AVG(Tenure)` calculates average tenure and `SUM(CashbackAmount)` adds cashback values. |
| 3. Percentage of churned customers who complained | The query filters to churned customers. In MySQL, `ComplaintReceived = 'Yes'` evaluates to 1 when true and 0 when false. `SUM()` counts the Yes values; dividing by `COUNT(*)` and multiplying by 100 calculates the percentage. |
| 4. City tier with the most churned Laptop & Accessory customers | `WHERE` applies both required filters. `GROUP BY CityTier` counts customers per tier. `ORDER BY ... DESC` ranks the counts, and `LIMIT 1` returns the leading tier. |
| 5. Most preferred payment mode among active customers | The query filters active customers, groups by payment mode, counts each group, sorts descending, and returns the top row. |
| 6. Total order-amount hike for single customers preferring Mobile Phone | `WHERE` requires both `MaritalStatus = 'Single'` and `PreferredOrderCat = 'Mobile Phone'`. `SUM()` totals the matching order-hike values. |
| 7. Average registered devices among UPI users | The query filters to UPI users and applies `AVG(NumberOfDeviceRegistered)`. |
| 8. City tier with the highest customer count | Customers are grouped by city tier, counted, sorted by count descending, and limited to the top result. |
| 9. Gender with the highest coupon usage | `GROUP BY Gender` creates gender groups. `SUM(CouponUsed)` totals coupons per group; sorting and limiting returns the highest total. |
| 10. Customer count and maximum app hours by category | The query groups by `PreferredOrderCat`, then calculates `COUNT(*)` and `MAX(HoursSpentOnApp)` for each category. |
| 11. Total orders for Credit Card users with maximum satisfaction | The subquery `SELECT MAX(SatisfactionScore) FROM customer_churn` finds the maximum satisfaction score across the whole table. The outer query filters Credit Card users with that score and sums their `OrderCount`. |
| 12. Average satisfaction score of customers who complained | The query filters `ComplaintReceived = 'Yes'` and calculates `AVG(SatisfactionScore)`. |
| 13. Categories among customers using more than five coupons | `WHERE CouponUsed > 5` filters the records. `DISTINCT` removes repeated category names from the output. |
| 14. Top three categories by average cashback | The query groups by category, calculates `AVG(CashbackAmount)`, sorts the averages descending, and returns three rows. |
| 15. Payment modes with average tenure 10 and more than 500 orders | The query groups by payment mode. `HAVING` filters the groups using `AVG(Tenure) = 10` and `SUM(OrderCount) > 500`. `HAVING` is used because these conditions apply to aggregate results. |
| 16. Distance categories and churn breakdown | `CASE` assigns a distance label based on the specified thresholds. Grouping by distance label and churn status counts customers in each combination. A second `CASE` in `ORDER BY` sorts the labels in the requested distance order. |
| 17. Married City Tier 1 customers above average order count | The outer query filters married customers in City Tier 1. A scalar subquery calculates the average `OrderCount` for all customers. The outer query keeps records with an order count greater than that average. |
| 18(a). Create and populate customer_returns | `CREATE TABLE` defines the return table and its data types. `ReturnID` is the primary key. `DATE` stores dates, and `DECIMAL(10,2)` stores refund amounts with two decimal places. `INSERT INTO` adds the eight supplied records. |
| 18(b). Return details for churned customers who complained | `INNER JOIN` matches the return and customer tables using `CustomerID`. The aliases `r` and `c` shorten table references. `ON` defines the matching key. `WHERE` retains only churned customers whose complaint status is Yes. `c.*` selects all columns from the matching customer row. |

### 8. Important SQL Clauses and Functions

| SQL term | Meaning |
|---|---|
| `SELECT` | Chooses columns and expressions to display. |
| `FROM` | Specifies the source table. |
| `WHERE` | Filters individual rows before grouping. |
| `AND` | Requires all connected conditions to be true. |
| `IS NULL` | Tests whether a value is missing. |
| `IS NOT NULL` | Tests whether a value is present. |
| `GROUP BY` | Forms groups for aggregate calculations. |
| `COUNT(*)` | Counts rows. |
| `AVG()` | Calculates the average of non-NULL numeric values. |
| `SUM()` | Adds numeric values. |
| `MAX()` | Returns the highest non-NULL value. |
| `ORDER BY ... DESC` | Sorts results from highest to lowest. |
| `LIMIT` | Restricts the number of returned rows. |
| `DISTINCT` | Removes duplicate output rows. |
| `HAVING` | Filters groups after aggregation. |
| `CASE` | Returns a value based on conditional branches. |
| `IF()` | MySQL function that returns one value if a condition is true and another if false. |
| `AS` | Assigns an alias to a column or table expression. |
| `INNER JOIN` | Returns matching rows from two tables. |
| `ON` | Specifies the join-matching condition. |
| `PRIMARY KEY` | Enforces unique, non-NULL row identifiers. |
| `COMMIT` | Saves pending transactional changes. |

### 9. Logical Processing Order of a SELECT Query

A useful way to understand a typical query is:

`FROM` (and `JOIN`) → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

This is the logical processing order, not necessarily the physical order chosen by MySQL's query optimizer. It helps explain why `WHERE` filters rows before grouping, while `HAVING` filters grouped results.

### 10. Saving Changes with COMMIT

```sql
COMMIT;
```

`COMMIT` saves pending transactional changes on the current connection. The script uses it after the data load and at the end of the workflow. Some MySQL DDL commands, such as `CREATE TABLE` and `ALTER TABLE`, can cause implicit commits, so not every schema change is necessarily reversible as one transaction.
