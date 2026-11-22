# olala-p2-cpu / sql-top-earners / seed 44 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the names of employees who earn more than 60000, highest salary first, ties broken by name alphabetically. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 269 tokens in 5.2s, finish: stop

```sql
SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;
```
Wait, but the user specified "highest salary first, ties broken by name alphabetically". So we want the highest salary first. We have:

SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;

Yes. That meets requirements. Also note that 'salary > 60000' but the problem says 'earn more than 60000', so it's correct. Then sort descending salary (highest first), then ascending name. Yes.

But the problem says "highest salary first, ties broken by name alphabetically". So if two have same salary, the one with lower name (alphabetically first) comes first? Actually ties broken by name alphabetically: we want order: highest salary first, then within same salary, order by name ascending (so alphabetical order). So ORDER BY salary DESC, name ASC is correct.

Thus final answer is: SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;

Return that.
