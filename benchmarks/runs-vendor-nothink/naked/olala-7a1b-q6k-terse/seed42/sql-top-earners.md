# olala-7a1b-q6k-terse / sql-top-earners / seed 42 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the names of employees who earn more than 60000, highest salary first, ties broken by name alphabetically. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 198 tokens in 2.3s, finish: stop

```sql
SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;
```

Note: The user request was to return names of employees with salary > 60000, highest salary first (DESC), ties broken alphabetically (ASC). But the table has a primary key id, but we are just selecting names. That query is correct. 

However, the question says highest salary first, ties broken by name alphabetically. So the query is:

```sql
SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;
```

But the user asked for "names of employees who earn more than 60000, highest salary first, ties broken by name alphabetically". That matches the query.

Answer: 

```sql
SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;
```
