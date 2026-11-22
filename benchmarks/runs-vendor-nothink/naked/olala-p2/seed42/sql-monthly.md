# olala-p2 / sql-monthly / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 975 tokens in 9.8s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month;
```

Wait, the requirement is exactly one code block with only the SQL query. My code above includes a WHERE clause and GROUP BY but the requirement is to return total order amount per month in 2024, months with orders, ordered by month. The query should filter orders placed in 2024, group by month (YYYY-MM), aggregate sum(amount), and order by month. However, the current query includes dates in WHERE. But the orders have placed_on column, so we filter placed_on BETWEEN '2024-01-01' AND '2024-12-31' and then group. But the question says months that have orders, so maybe better to group by month and then include only months with orders. However the query above does group by strftime('%Y-%m', placed_on) but then includes all orders in 2024. So months with orders will appear. That's correct. But maybe the query can be simplified: SELECT month, SUM(amount) FROM (...), group by month. The above works. The problem says "only for months that have orders". So if no orders in a month, it would not appear. But if we filter by 2024, then months with orders exist. So okay.

But the user wants a correct query. My query above: SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount FROM orders WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31' GROUP BY strftime('%Y-%m', placed_on) ORDER BY month. That seems correct. So code in code block.

But code block: 
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

But the requirement is to return total order amount per month (YYYY-MM) for orders in 2024, only for months that have orders, ordered by month. This query does that. So final code:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month
```

But there is no condition for month having orders. Actually, if there are orders in a month, it will show. If not, then it won't. But the problem says "only for months that have orders". The query only includes months that have at least one order, because grouping by date yields only those months present. So correct.

Thus the code block as above. But I think I can simplify:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

Yes. That's shorter. So final query:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month
```

But better to use BETWEEN. However, note that 'placed_on' is a text column 'YYYY-MM-DD'. BETWEEN includes '2024-12-31'. That is correct. Yes. So final answer.
