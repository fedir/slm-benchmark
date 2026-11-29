# bonsai25-mlx-mtp-p2 / sql-top-earners / seed 42 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the names of employees who earn more than 60000, highest salary first, ties broken by name alphabetically. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 30 tokens in 2.0s, finish: stop

```sql
SELECT name
FROM employees
WHERE salary > 60000
ORDER BY salary DESC, name ASC;
```
