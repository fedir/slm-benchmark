# olala-p2-q8safe / sql-monthly / seed 44 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 1330 tokens in 14.3s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY month
ORDER BY month;
```

Wait, but the requirement: "only for months that have orders". So we need to ensure that we include months with zero orders? Actually, the user said "for orders placed in 2024, only for months that have orders". So months with orders only. That means we only output months that have at least one order. The above query will group by month and sum. If there are no orders for a month, it won't appear because it's excluded by the WHERE clause? Actually, with WHERE placed_on between Jan and Dec 2024, and grouping, we get only months that have orders. But if we want to include months even if no orders? The requirement: "only for months that have orders". So only months with orders, not including zero. So the above works.

But need to ensure that placed_on is a DATE. Actually placed_on is TEXT with format 'YYYY-MM-DD'. So we can use strftime to extract month. However, we need to filter placed_on for 2024. The WHERE clause is correct.

But the question also says "total order amount per month (as 'YYYY-MM')". That is the month as a string 'YYYY-MM'. The query uses strftime which returns 'YYYY-MM' for date. Good.

But we need to ensure months that have orders: we can't filter months with no orders? The WHERE clause excludes months outside 2024, but months that have orders may be some months within. The SUM(amount) will be zero for months with no orders if we didn't include them. But we filtered orders. Actually orders only have rows for those months; months with no orders aren't present because we have no orders. So it's fine.

But the user wants months that have orders, so the query will return months that have orders. Good.

But we should check if the query is correct: SELECT strftime('%Y-%m', placed_on) as month, SUM(amount) as total_amount. Then GROUP BY month. Order by month.

But I see that we need to use the column orders.customer_id? No, because we are just selecting from orders. The customers table isn't used.

So final query: 
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY month
ORDER BY month;

But the user wants the month as string in 'YYYY-MM' format. strftime gives exactly that.

Alternatively we could also use: SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount FROM orders WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31' GROUP BY month ORDER BY month;

Yes.

Thus code block:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount FROM orders WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31' GROUP BY month ORDER BY month
```

But the previous I wrote:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount
FROM orders
WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'
GROUP BY month
ORDER BY month
```

The parentheses are needed for aliasing? Actually alias is fine.

But the problem: "only for months that have orders". The above query only includes months that have orders because we filter placed_on in 2024 and group by month. If a month has no orders, it won't be present because there are no rows. So that's correct.

Thus I'll output:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount FROM orders WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31' GROUP BY month ORDER BY month
```

But I want to keep the query short. I can remove unnecessary spaces. But it's okay.

Alternatively, we can write:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) FROM orders WHERE placed_on BETWEEN '2024-01-01' AND '2024-12-31' AND strftime('%Y-%m', placed_on) IS NOT NULL GROUP BY month ORDER BY month
```

But that's overcomplicated. The original is fine.

I'll go with the simple version:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount FROM orders WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31' GROUP BY month ORDER BY month
```

But need to check: 'placed_on >= '2024-01-01' AND placed_on <= '2024-12-31'' includes all dates of 2024? That's correct.

Thus final code block:

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total_amount FROM orders WHERE placed_on >= '2024-01-01' AND placed_on <= '2024-12-31' GROUP BY month ORDER BY month
```
