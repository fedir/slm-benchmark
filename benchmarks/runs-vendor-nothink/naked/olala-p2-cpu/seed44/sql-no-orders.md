# olala-p2-cpu / sql-no-orders / seed 44 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the names of customers who have placed no orders, ordered by name. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 211 tokens in 3.4s, finish: stop

```sql
SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
```

But note the requirement: "write one SQLite query that returns the names of customers who have placed no orders, ordered by name." So indeed the query should be SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name; Actually, they didn't ask for ORDER BY explicitly, but they said "ordered by name". The query above doesn't order by name, so need to add ORDER BY. So final query: SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name; That's correct. But they said "only the SQL query in a code block". So output should be:

```sql
SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name;
```

That matches requirement.
