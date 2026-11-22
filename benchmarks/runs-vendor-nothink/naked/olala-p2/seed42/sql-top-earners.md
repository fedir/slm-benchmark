# olala-p2 / sql-top-earners / seed 42 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the names of employees who earn more than 60000, highest salary first, ties broken by name alphabetically. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 297 tokens in 3.2s, finish: stop

```sql
SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;
```
Wait but the user asks: "names of employees who earn more than 60000, highest salary first, ties broken by name alphabetically." So order by salary desc, then name asc. The query: SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC; That is correct. But ensure that we use proper quoting? No need. The answer should be exactly that. The earlier code block I gave had SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;. That meets the requirement. But note that the table name is employees. Yes. And the columns are name, dept, salary, manager_id. So yes. The answer: SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;

Check the instruction: "Return exactly one code block with ONLY the SQL query". So just the query inside a code block. There is no extra text. So:

```sql
SELECT name FROM employees WHERE salary > 60000 ORDER BY salary DESC, name ASC;
```

Yes. That is correct.
