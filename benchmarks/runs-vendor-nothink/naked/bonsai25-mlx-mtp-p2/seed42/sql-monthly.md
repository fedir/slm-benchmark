# bonsai25-mlx-mtp-p2 / sql-monthly / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 69 tokens in 3.4s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on < '2025-01-01'
GROUP BY month
ORDER BY month;
```
