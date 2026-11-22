# olala-p2-cpu / sql-no-orders / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the names of customers who have placed no orders, ordered by name. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 394 tokens in 5.4s, finish: stop

```sql
SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
```
But wait, the second subquery returns customer_ids with orders. The customers without orders are those not in that set. So we can do:

SELECT c.name FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);

But they asked to order by name. The simplest correct query: SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name;

That is the simplest. So:

SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name;

But the requirement: "tables customers(id INTEGER PRIMARY KEY, name TEXT) and orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)". The id in customers is primary key. We need to select names of customers who have no orders: customers where no rows in orders with that customer id.

So SELECT name FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id) ORDER BY c.name;

But it's simpler to use the NOT IN. But if you have customers who have never placed orders, but also customers who have placed orders but the not in returns true? Actually, NOT IN (customer_ids of orders) will return customers that are not in that set. That's correct.

But maybe some customers have no orders at all? The IN will ignore them. So the query should be:

SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name;

Yes.

Thus the answer is:

SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name;

Now it is the simplest correct. I'll output it.
