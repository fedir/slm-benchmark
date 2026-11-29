# bonsai-p2 / sql-monthly / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: the query fails: OperationalError: no such function: year)

- 51 tokens in 1.3s, finish: stop

```sql
SELECT substr(placed_on, 1, 7) as month, SUM(amount) as total
FROM orders
WHERE year(placed_on) = 2024
GROUP BY month
ORDER BY month;
```
