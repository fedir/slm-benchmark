# olala-p2-q8safe / sql-monthly / seed 43 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 1003 tokens in 11.6s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month;
```

But we need to have exactly one SQL query that returns total order amount per month in 2024, months with orders only, ordered by month. The above query does not filter months that have orders but only filters for 2024. Actually, the month is generated from placed_on. All months between 2024-01-01 and 2024-12-31 will have at least one row if orders exist. The requirement: "only for months that have orders" means we need to filter for months that appear in the result, not necessarily months that have orders placed in 2024. But if we group by month, months that have orders in 2024 will be included. There's no need to filter months that don't have any orders, as we group by month, months with no orders would not appear. So it's fine. However, the query includes all months from 2024-01-01 to 2024-12-31 and then sums amounts. It includes months with orders. So it's correct. But the requirement: "only for months that have orders" might imply we need to filter only those months that have orders, not all months in the year. Actually, the sum is per month group, so if we have month '2024-05', it means there are orders for that month, so it's okay. So the query is correct. But note the query may include months that have orders (which are only 2024). So it's fine.

But wait: The problem: "write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month". So we need to consider months that have orders, which we are getting per group. The months that have no orders in that month would not be included. So using grouping is correct.

But maybe we need to use 'GROUP BY month' after date extraction, so months that appear in the data. There's no need for filtering month.

Thus: SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31' GROUP BY month ORDER BY month; This is simpler. But note, there is no date range for month, but the condition ensures placed_on is in 2024, so we can also do:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month;

Now months that have at least one order: So this is correct. The month is from placed_on. But if there are multiple orders per month, the sum is correct.

Thus answer: SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31' GROUP BY month ORDER BY month;

But note: The problem wants the month as 'YYYY-MM' exactly. strftime does that. The query returns month. So final: SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31' GROUP BY month ORDER BY month;

But need only one code block, no extra text. The code block should have that query.

Thus final code: 
```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31' GROUP BY month ORDER BY month;
```
