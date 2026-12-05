# Use Role-Based Prompting

## What I Did
Tested a basic prompt without a role and an improved role-based prompt using an AI tool, showing the exact prompts, outputs, and what changed, without sharing any private or personal data.

## How to See It
Read this file (`role-based-prompting/README.md`) in this public GitHub repository.

## Prompts and Outputs

### 1. Basic Prompt (No Role)
* **Prompt:** Explain how to debug a slow SQL query.
* **Output:**
Check slow queries using EXPLAIN, add indexes on frequently filtered columns, avoid SELECT *, and optimize JOIN conditions.

### 2. Improved Prompt (Role-Based Prompt)
* **Prompt:** Act as a senior database performance engineer. Give 4 practical steps to debug a slow SQL query, keeping each step concise and focused on production databases.
* **Output:**
1. Run EXPLAIN ANALYZE to inspect actual execution plans, sequential scans, and row estimates.
2. Check missing or selective indexes on WHERE, JOIN, and ORDER BY columns.
3. Reduce data scanned by selecting only needed columns and filtering early.
4. Rewrite correlated subqueries or heavy joins and review lock/IO bottlenecks.

## What Changed and Why
Assigning a specific role ("senior database performance engineer") and clear constraints shifted the response from generic beginner tips to practical, production-focused debugging steps.

## What I Learned
Defining a clear role sets the right expertise level and tone, and saving both the exact prompts and outputs makes improvements easy to review.
