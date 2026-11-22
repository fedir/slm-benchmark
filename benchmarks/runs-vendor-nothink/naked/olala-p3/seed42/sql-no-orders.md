# olala-p3 / sql-no-orders / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the names of customers who have placed no orders, ordered by name. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: the query fails: ProgrammingError: You can only execute one statement at a time.)

- 24 tokens in 0.6s, finish: stop

SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders); ORDER BY name;
