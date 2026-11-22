# olala-7a1b-q6k-terse / sql-monthly / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: the query fails: OperationalError: near "HAVING": syntax error)

- 920 tokens in 9.3s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE strftime('%Y', placed_on) = '2024'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month
HAVING SUM(amount) > 0;
```

Wait, but the question asks for the total order amount per month for orders in 2024, only for months that have orders, ordered by month. So we need to group by month, sum the amount, and only include months with orders. 

The query should be:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
HAVING COUNT(*) > 0
ORDER BY month;
```

But is that correct? The requirement says 'only for months that have orders' - this is implied by the group by. However, the above query includes the WHERE condition for 2024. But we also need to only include months with orders. The HAVING clause would ensure that. But in the original query, we don't know if the month has any orders - if no orders for a month, it wouldn't appear in the group. So the first query is okay.

Let's refine: 

We need months in 2024 with orders. The WHERE clause filters orders in 2024. Then we group by month. 

Thus:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month;
```

That only includes months with orders since no months would be in the group otherwise. But the question says 'only for months that have orders', so this is correct.

Thus final query:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE strftime('%Y', placed_on) = '2024'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month;
```

Alternatively, better to include the date range. But the problem says "placed in 2024". So the date condition is not necessary if we assume placed_on between 1-1-1 and 31-12-31? Actually we need to ensure only 2024. So:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month;
```

But the question states "orders placed in 2024". So that includes months. I think we need to use:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month;
```

Yes.

Final answer: 

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month;
```
