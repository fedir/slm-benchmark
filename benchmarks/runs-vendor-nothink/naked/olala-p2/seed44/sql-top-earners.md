# olala-p2 / sql-top-earners / seed 44 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the names of employees who earn more than 60000, highest salary first, ties broken by name alphabetically. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 377 tokens in 4.1s, finish: stop

```sql
SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;
```
Wait, but the user specified "highest salary first, ties broken by name alphabetically". So we want the highest salary first. To sort highest salary first, we use salary DESC. Ties broken alphabetically means name ASC (or DESC? Typically alphabetical order is ascending: A to Z). The requirement: "highest salary first, ties broken by name alphabetically". So sort by salary DESC then name ASC. So the query is:

SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;

But I need to check: highest salary first, so salary descending, then name ascending. Yes.

Thus the SQL query is: SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;

But is there a better? Also note: employee names should be returned, so we select name. So this is correct.

The user said "Write one SQLite query that returns the names of employees who earn more than 60000, highest salary first, ties broken by name alphabetically." So the SQL:

SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;

But the phrase "highest salary first" means sort by salary descending. Ties broken by name alphabetically means sorted by name ascending. Yes.

Thus final query: SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;

But I need to ensure no extra spaces: no, it's fine.

Thus code block with that.
