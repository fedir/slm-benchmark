# olala-p2 / sql-monthly / seed 43 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 527 tokens in 5.6s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on LIKE '2024-%'
GROUP BY month
HAVING COUNT(*) > 0
ORDER BY month;
```

Wait but need only months with orders? Actually HAVING COUNT(*)>0 already includes months with at least one order. But better: SELECT strftime('%Y-%m', placed_on) as month, SUM(amount) as total_amount FROM orders WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31' GROUP BY month ORDER BY month. But need only months that have orders. In original prompt: only for months that have orders. So use HAVING COUNT(*)>0. So final query: SELECT strftime('%Y-%m', placed_on) as month, SUM(amount) as total_amount FROM orders WHERE placed_on LIKE '2024-%' GROUP BY month HAVING COUNT(*)>0 ORDER BY month. But need to group by month. Actually we can group by month as from strftime gives month string. The correct query: SELECT strftime('%Y-%m', placed_on) as month, SUM(amount) as total_amount FROM orders WHERE placed_on LIKE '2024-%' GROUP BY month HAVING SUM(amount) > 0 ORDER BY month. But HAVING SUM(amount) >0 is redundant. Better: SELECT strftime('%Y-%m', placed_on) as month, SUM(amount) as total_amount FROM orders WHERE placed_on LIKE '2024-%' GROUP BY month ORDER BY month. But does it include months without orders? No. So no need HAVING. So final query: SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount FROM orders WHERE placed_on LIKE '2024-%' GROUP BY month ORDER BY month. That returns months with at least one order? No because if month has no orders, it won't appear. So safe.

So query: SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount FROM orders WHERE placed_on LIKE '2024-%' GROUP BY month ORDER BY month.

That's correct.

Thus final:
