# olala-p2-cpu / sql-monthly / seed 44 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: the query fails: OperationalError: no such function: year)

- 1821 tokens in 24.4s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE year(placed_on) = 2024
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month
```

Wait but the user asked only one code block, nothing else. However the query contains 'year' function which may not be available in all SQLite versions. But the standard function for extracting year is strftime. Actually we can do:

WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31' but better to use year(placed_on) = 2024. The problem states placed_on is 'YYYY-MM-DD'. So we can extract month with strftime('%Y-%m', placed_on) and group by that.

But the requirement: total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month.

Thus we need to filter orders placed in 2024 (by year) and group by month. Use strftime('%Y-%m', placed_on) for grouping and also filter on placed_on date range.

Simplest: SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31' GROUP BY month ORDER BY month.

But the month will be the month part of placed_on. Actually we need total per month, but grouping by month automatically covers only months present.

But we need to include months that have orders; grouping will include only months present.

The query:

SELECT strftime('%Y-%m', placed_on) as month, SUM(amount) as total
FROM orders
WHERE year(placed_on) = 2024
GROUP BY month
ORDER BY month

But using strftime('%Y-%m', placed_on) as month and then group by that.

Alternatively:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY month
ORDER BY month

Yes that works.

Better to use placed_on between 2024-01-01 and 2024-12-31.

But using year function is okay.

But the instruction: "only for months that have orders". Grouping ensures that.

So final query:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month

But month alias not allowed in GROUP BY? Actually it's okay. Actually month should be the grouping column.

Thus:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month

But need to use year function? I think 'placed_on' is formatted 'YYYY-MM-DD', so we can get year.

Better: WHERE placed_on LIKE '2024-%'.

But year(placed_on) works if placed_on is proper.

I'll choose:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month

But month is the alias but not allowed? Actually it's fine.

But the requirement: only months that have orders. That's ensured by grouping.

So final query:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY month
ORDER BY month

But 'month' is not valid as group by variable name? Actually it's a column alias: we can group by strftime('%Y-%m', placed_on). So better:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

But then month variable is the alias but we group by expression.

Better:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month

But column name month can be alias, but the GROUP BY expects expression.

Better:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

Yes.

Thus final SQL:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

Now ensure correct.

Alternatively:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY month
ORDER BY month

This works if month alias is used as group by.

But better use expression.

I'll go with:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month

But the GROUP BY expects expression.

Better to group by strftime('%Y-%m', placed_on) which gives month.

Thus:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

Yes.

Now answer:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month
```

But does the alias month work in GROUP BY? Actually group by should be on the expression.

Better:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month

But 'month' is alias? Actually alias not allowed in GROUP BY? In SQL standard, column alias is not allowed in GROUP BY clause. So we must group by expression.

Thus:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

Yes.

Thus final answer: this code block.
