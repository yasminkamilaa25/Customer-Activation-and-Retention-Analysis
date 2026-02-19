# Customer Activation and Retention Analysis
Adapting Product Analytics Framework to Distribution Transaction Data

## Business Objective
The objective of this analysis is to evaluate customer activation and retention behaviour based on join cohorts, and identify behavioral patterns that influence long-term engagement and revenue growth.

Key Questions:


1.   How does customer retention evolve over time after joining?
2.   Does acquisition channel influence retention quality?
3.   Does early transaction behaviour impact long-term value?





## Dataset Overview
The dataset consists of three tables:
1. Customers


*   custcode
*   custyr
*   custmth
*   custchan
*   br_code

2. Transactions
*   custcode
*   tr_date
*   qty
*   netto
*   item
*   br_code

3. Branches
*   br_code
*   br_name
*   br_area

All data has been anonymized and adjusted for portofolio purposes.

## Data Preparation
First, join the customer, transaction and branches data to construct a behavioral dataset for cohort analysis.

# Import required library
import sqlite3
import pandas as pd
import numpy as np

from google.colab import files
uploaded = files.upload()

transaction = pd.read_excel("Transaction.xlsx")
customer = pd.read_excel("Customer.xlsx")
branches = pd.read_excel("Branches.xlsx")

#Checking data
transaction.head()
transaction.info()

transaction['tr_date'] = pd.to_datetime(
    transaction['tr_date'],
    unit='D',
    origin='1899-12-30'
)

transaction.info()

transaction.head()

#Connect to database
conn = sqlite3.connect('Database.db')

transaction.to_sql("Transaction", conn, if_exists="replace", index=False)
customer.to_sql("customer", conn, if_exists="replace", index=False)
branches.to_sql("branches", conn, if_exists="replace", index=False)

transaction.to_sql(
    'Transaction',
    conn,
    if_exists='replace',
    index=False
)


cursor = conn.cursor()

query = """SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';"""
pd.read_sql_query(query, conn)

# Check tables
query = """select * from "Transaction" limit 5"""
pd.read_sql_query(query,conn)

# Check tables
query = """select * from "Transaction" limit 5"""
pd.read_sql_query(query,conn)

transaction[['tr_date']].head()


## Cohort Definition
Cohort is defined as the month of customer registration. Month index represents the number of months since the customer joined.


transaction['tr_date'] = transaction['tr_date'].dt.date

query = """
WITH monthly AS (
    SELECT
        custcode,
        DATE(strftime('%Y-%m-01', tr_date)) AS transaction_month
    FROM "Transaction"
),

first_purchase AS (
    SELECT
        custcode,
        MIN(transaction_month) AS cohort_month
    FROM monthly
    GROUP BY custcode
),

final AS (
    SELECT
        m.custcode,
        f.cohort_month,
        m.transaction_month,
        (
            (strftime('%Y', m.transaction_month) - strftime('%Y', f.cohort_month)) * 12 +
            (strftime('%m', m.transaction_month) - strftime('%m', f.cohort_month))
        ) AS month_index
    FROM monthly m
    JOIN first_purchase f
        ON m.custcode = f.custcode
)

SELECT
    cohort_month,
    month_index,
    COUNT(DISTINCT custcode) AS total_customer
FROM final
GROUP BY cohort_month, month_index
ORDER BY cohort_month, month_index;
"""

cohort_result = pd.read_sql_query(query, conn)
cohort_result.head()


cohort_table = cohort_result.pivot(
    index='cohort_month',
    columns='month_index',
    values='total_customer'
)
cohort_table

## Retention Calculation
Retention rate is calculated as the percentage of active customers in each month_index divided by cohort size.

cohort_retention = cohort_table.div(cohort_table[0], axis=0)
cohort_retention.round(2)


query = """WITH base_data AS (
    SELECT
        custcode,
        strftime('%Y-%m-01', tr_date) AS order_month
    FROM "Transaction"
),

-- Calculate first month transaction (cohort)
first_purchase AS (
    SELECT
        custcode,
        MIN(order_month) AS cohort_month
    FROM base_data
    GROUP BY custcode
),

-- Group all transaction with cohort and month index
cohort_data AS (
    SELECT
        b.custcode,
        f.cohort_month,
        b.order_month,
        (
            (strftime('%Y', b.order_month) - strftime('%Y', f.cohort_month)) * 12 +
            (strftime('%m', b.order_month) - strftime('%m', f.cohort_month))
        ) AS month_index
    FROM base_data b
    JOIN first_purchase f
        ON b.custcode = f.custcode
),

-- Calculate the total of active customer per cohort & month
cohort_counts AS (
    SELECT
        cohort_month,
        month_index,
        COUNT(DISTINCT custcode) AS active_customers
    FROM cohort_data
    GROUP BY cohort_month, month_index
),

-- Calculate total customer per cohort (M0)
cohort_size AS (
    SELECT
        cohort_month,
        COUNT(DISTINCT custcode) AS total_customers
    FROM first_purchase
    GROUP BY cohort_month
)

-- Final table
SELECT
    c.cohort_month,
    c.month_index,
    s.total_customers,
    c.active_customers,
    ROUND(CAST(c.active_customers AS REAL) / s.total_customers, 2) AS retention_rate
FROM cohort_counts c
JOIN cohort_size s
    ON c.cohort_month = s.cohort_month
ORDER BY c.cohort_month, c.month_index"""
cohort_result = pd.read_sql_query(query, conn)
cohort_result.head()

cohort_pivot = cohort_result.pivot(
    index='cohort_month',
    columns='month_index',
    values='retention_rate'
)

cohort_pivot
