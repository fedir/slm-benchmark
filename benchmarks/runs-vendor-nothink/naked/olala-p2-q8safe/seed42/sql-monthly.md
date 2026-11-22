# olala-p2-q8safe / sql-monthly / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 889 tokens in 9.9s, finish: stop

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total
FROM orders
WHERE strftime('%Y', placed_on) = '2024'
GROUP BY month
ORDER BY month
```

Wait but the user wants "the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month." So we need to get months that have at least one order in 2024. But the query above uses strftime('%Y-%m', placed_on) as month, but it will produce months with no orders? Actually, the query will produce months present in data, but if no orders for a month, it won't be included? The condition in WHERE: strftime('%Y', placed_on) = '2024' ensures orders placed in 2024, but for months with no orders in 2024, they won't appear. The user wants total order amount per month for 2024 orders, only months that have orders. So the above query works: it groups orders from 2024, and by month, and orders by month. However, it will produce months that have orders only. The month column is derived from placed_on, so it will be all months present in 2024 that have orders. But if we want every month from 2024 with orders, we need to generate all months. The user wants "only for months that have orders" meaning only months with at least one order. So using GROUP BY month, and ordering by month yields only months with data. That is correct. The requirement: "only for months that have orders". The query does that. So it's fine.

But the user also says "Return the total order amount per month (as 'YYYY-MM')". So the query returns month as 'YYYY-MM' and sum amount. It also uses strftime('%Y-%m', placed_on) for grouping; but grouping by month should be enough.

Now, the query might need to filter out orders that are not in 2024? The WHERE clause ensures that.

So the final answer: 

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE strftime('%Y', placed_on)='2024' GROUP BY month ORDER BY month
```

But to ensure months with no orders (but there are no such months because we only include orders from 2024). Actually, the months that appear in the result are those with at least one order. That's correct.

However, to strictly guarantee all months in 2024 are included, even if no orders, we would need to generate all months from 01-01-01 to 12-31-2024. But the user said "only for months that have orders" which is satisfied. So it's fine.

But perhaps they want a month column that is all months that have orders. The query above is correct.

So the answer: 

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE strftime('%Y', placed_on)='2024' GROUP BY month ORDER BY month
```

But we need to be careful: The user said "as 'YYYY-MM' for each month". Using strftime('%Y-%m') returns that. Good.

Thus the code block is: 

```sql
SELECT strftime('%Y-%m', placed_on) AS month, SUM(amount) AS total FROM orders WHERE strftime('%Y', placed_on)='2024' GROUP BY month ORDER BY month
```

But the user may want to ensure the month is present even if no orders? No, they want months that have orders. So it's fine.

Thus answer: code block with that SQL.

Now I output only the SQL query in a code block.
