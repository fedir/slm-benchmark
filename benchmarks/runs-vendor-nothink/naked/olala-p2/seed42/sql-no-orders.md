# olala-p2 / sql-no-orders / seed 42 / naked

## Prompt

Tables `customers(id INTEGER PRIMARY KEY, name TEXT)` and `orders(id INTEGER PRIMARY KEY, customer_id INTEGER, amount INTEGER, placed_on TEXT)` (`placed_on` is 'YYYY-MM-DD'). Write one SQLite query that returns the names of customers who have placed no orders, ordered by name. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 276 tokens in 3.0s, finish: stop

```sql
SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
```
But wait, the customers table includes all customers, orders have customer_id. To get customers with no orders, we need to select customers whose id is not in the orders' customer_id. So:

```sql
SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
```

But also ensure we order by name.

However the user asked: "names of customers who have placed no orders, ordered by name". So query: SELECT name FROM customers WHERE NOT EXISTS (SELECT 1 FROM orders WHERE orders.customer_id = customers.id) ORDER BY name;

But the simplest: SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name;

Actually, yes: customers without orders. The subquery (SELECT customer_id FROM orders) gives all customer_ids of orders. Those customers not present have no orders. So query is:

SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders) ORDER BY name;

But what if a customer has multiple orders? This works because id NOT IN returns those not in the set. Correct.

Thus output the code block.
