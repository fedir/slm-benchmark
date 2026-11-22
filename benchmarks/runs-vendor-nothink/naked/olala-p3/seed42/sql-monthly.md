# olala-p3 / sql-monthly / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the total order amount per month (as 'YYYY-MM') for orders placed in 2024, only for months that have orders, ordered by month. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: the query fails: OperationalError: no such function: year)

- 139 tokens in 1.8s, finish: stop

SELECT strftime('%Y-%m', placed_on) as month, SUM(amount) as total_amount
FROM orders
WHERE year(placed_on) = 2024
GROUP BY strftime('%Y-%m', placed_on)
ORDER BY month ASC;
