# ornith-p1 / sql-monthly / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: returned [] (0 rows), expected [('2024-01', 150), ('2024-02', 70), ('2024-03', 210)] (3 rows))

- 57 tokens in 1.7s, finish: stop

```sql
SELECT substr(placed_on, 1, 7) AS month, SUM(amount) AS total
FROM orders
WHERE substr(placed_on, 1, 4) = 2024
GROUP BY month
ORDER BY month;
```
