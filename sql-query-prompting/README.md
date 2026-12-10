# Generate SQL Query Prompts

## Overview
What I did: Tested and compared three prompt versions on the same database question using a free AI tool to generate an accurate SQL query without using any real personal or private data.

## Same Input / Task Used Across All 3 Versions
**Goal:** Find the top 5 customers by total completed order amount in the last 30 days.




## Version 1 (Vague Prompt — Without Schema)

### Prompt
Write an SQL query to get the top 5 customers who spent the most money in the last 30 days.

### Output
SELECT customer_id, SUM(amount) AS total_spent
FROM orders
WHERE order_date >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
GROUP BY customer_id
ORDER BY total_spent DESC
LIMIT 5;

### Observation
The AI guessed table and column names (orders, amount, order_date), missed joining the customer name, and did not filter out cancelled or pending orders.



## Version 2 (With Table Schema)

### Prompt
Write an SQL query using this schema:
- customers(customer_id, full_name, city)
- orders(order_id, customer_id, order_total, status, created_at)

Find the top 5 customers by total spending in the last 30 days.

### Output
SELECT c.customer_id, c.full_name, SUM(o.order_total) AS total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
WHERE o.created_at >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY c.customer_id, c.full_name
ORDER BY total_spent DESC
LIMIT 5;

### Observation
Using the schema fixed the table/column names (order_total, created_at) and added the JOIN for full_name, but it still included unpaid/cancelled orders and didn't specify the SQL dialect.



## Version 3 (Best — Schema + Business Rules + Dialect)

### Prompt
Act as a senior SQL developer. Write a PostgreSQL query using this exact schema:
- customers(customer_id, full_name, city)
- orders(order_id, customer_id, order_total, status, created_at)

Requirements:
1. Return customer_id, full_name, and total_spent (rounded to 2 decimal places).
2. Include only orders where status = 'completed'.
3. Filter for orders placed in the last 30 days using CURRENT_DATE - INTERVAL '30 days'.
4. Sort by total_spent descending and limit to top 5.
5. Add brief inline comments explaining each clause.

### Output
SELECT 
    c.customer_id,
    c.full_name,
    ROUND(SUM(o.order_total), 2) AS total_spent
FROM customers c
-- Join orders to link customer names with their transactions
INNER JOIN orders o 
    ON c.customer_id = o.customer_id
-- Filter for completed orders within the last 30 days
WHERE o.status = 'completed'
  AND o.created_at >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY c.customer_id, c.full_name
ORDER BY total_spent DESC
LIMIT 5;



## Comparison: What Worked Best & Why
- **Best Version:** Version 3 worked best.
- **Why:**
  - Version 1 guessed column names and missed key filters.
  - Version 2 used real column names from the schema, which prevented syntax errors, but missed business logic (status = 'completed').
  - Version 3 combined the table schema, exact filtering rules, SQL dialect (PostgreSQL), and formatting instructions, producing a production-ready query with zero guesswork.

## How to View My Work
1. Open the sql-query-prompts/ folder in this GitHub repository.
2. Read README.md to compare all three prompt versions, outputs, and explanations.

## What I Learned
- Always provide the exact table schema so the AI uses real table and column names instead of guessing.
- Adding business rules (like order status) and specifying the SQL dialect avoids subtle logic bugs.
-
