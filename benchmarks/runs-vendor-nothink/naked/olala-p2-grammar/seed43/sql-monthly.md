# olala-p2-grammar / sql-monthly / seed 43 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 65 tokens in 1.0s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) as month, SUM(amount) as total_amount
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month;
```
