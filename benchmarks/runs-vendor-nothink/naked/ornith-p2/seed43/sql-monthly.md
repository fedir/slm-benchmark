# ornith-p2 / sql-monthly / seed 43 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 59 tokens in 1.7s, finish: stop

```sql
SELECT substr(placed_on, 1, 7) AS month, SUM(amount) AS total_amount
FROM orders
WHERE substr(placed_on, 1, 4) = '2024'
GROUP BY month
ORDER BY month;
```
