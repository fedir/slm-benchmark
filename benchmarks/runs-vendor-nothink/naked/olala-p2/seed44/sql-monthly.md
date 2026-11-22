# olala-p2 / sql-monthly / seed 44 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: the query fails: OperationalError: no such function: year)

- 1662 tokens in 17.2s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE year(placed_on) = 2024
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month
```

Wait, but the problem requires to return total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. 

The query needs to filter orders placed in 2024, group by month, sum amounts, only include months with at least one order. The previous query uses strftime('%Y-%m', placed_on) as month and groups by it. Then it uses WHERE year(placed_on) = 2024. However, the problem says "only for months that have orders", meaning that months with no orders should not appear. So we must group by month only for those months that have orders in 2024. 

The WHERE clause filters for orders placed in 2024. Then grouping by month gives months where at least one order exists (since orders are only in 2024). So no need to explicitly filter out months with no orders because the WHERE clause already restricts to 2024 orders. Then we select the sum of amounts per month. 

But wait: The problem says "only for months that have orders". This implies that we must include only months that have orders (i.e., there is at least one order in that month). Our query does that because grouping by month and then aggregating only includes months that have orders (because only orders from 2024 are included). 

However, the WHERE clause restricts orders to year 2024, so grouping by month across all years 2024 will only include months with orders in 2024. So we don't need a separate filter. 

The query uses strftime('%Y-%m', placed_on) for grouping. Then we can group by month. The problem says "ordered by month". So the ORDER BY should be month.

But the original query I wrote used strftime('%Y-%m', placed_on) as month. However, the problem says "total order amount per month (as 'YYYY-MM')". That's exactly what strftime gives. So that's correct.

Now, the SQL. The problem also says "Write one SQLite query...". The query should be:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE year(placed_on) = 2024
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

This is the correct query.

But the original answer I wrote had a WHERE clause for year(placed_on) = 2024. The strftime function for year(placed_on) returns 2024 if placed_on is in 2024. However, using year(placed_on) may not be ideal if placed_on is a string. But the problem says placed_on is 'YYYY-MM-DD', so we can parse year. However, to be safe, we can filter on the date. Alternatively, we could use:

WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'

But the problem says "placed_on is 'YYYY-MM-DD'", so we can check year. However, the problem wants orders placed in 2024. But the stored placed_on format is 'YYYY-MM-DD', so using year(placed_on) = 2024 is acceptable. But in SQLite, year(placed_on) returns a number. However, in the context of the problem, it's acceptable.

But to be precise, the condition "orders placed in 2024" would be orders placed between 2024-01-01 and 2024-12-31. So using:

WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'

But the question does not specify the exact condition, just that the orders are placed in 2024. So using year(placed_on) = 2024 is simpler.

But in SQLite, we can do:

WHERE year(placed_on) = 2024

But this would be correct because placed_on is a string in 'YYYY-MM-DD' format. year(placed_on) returns the year. So that is okay.

Thus, the query:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE year(placed_on) = 2024
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month

But note: the problem says "only for months that have orders" - which is satisfied because we only have orders in 2024, and grouping by month ensures only months with orders appear.

So the final query is:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE year(placed_on) = 2024 GROUP BY strftime('%Y-%m', placed_on) ORDER BY month

But the problem says: "Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month."

We should include only months with orders. So the query is as above.

But is the WHERE clause correct? Yes. And the GROUP BY: group by the month derived from placed_on. 

Thus, I'll output the query exactly as:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE year(placed_on) = 2024 GROUP BY strftime('%Y-%m', placed_on) ORDER BY month

But the problem says "Only for months that have orders" - which is satisfied because if a month has no orders in 2024, it wouldn't appear in the grouping (since no orders). So the result only includes months that have orders in 2024.

Thus, the final answer is:

SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE year(placed_on) = 2024 GROUP BY strftime('%Y-%m', placed_on) ORDER BY month

But in SQLite, the function year(placed_on) returns an integer. However, the date 'placed_on' is a string in 'YYYY-MM-DD' format. So year(placed_on) returns 2024 for dates in 2024. That's correct.

Thus, the query is correct.

But the original solution used date functions. It is acceptable.

Thus, output the query in a code block.

I'll write it as:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE year(placed_on) = 2024 GROUP BY strftime('%Y-%m', placed_on) ORDER BY month
```

But the problem said: "only for months that have orders". The query does this. The months with no orders are excluded because they aren't in the orders table.

So, I'll output this. 

Wait: the problem says "only for months that have orders". In the result, months with no orders are not present, so we don't have to filter them out. Our query does this correctly.

Thus, the final query is as above.
