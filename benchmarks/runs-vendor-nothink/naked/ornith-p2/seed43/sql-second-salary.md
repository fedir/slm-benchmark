# ornith-p2 / sql-second-salary / seed 43 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the second highest DISTINCT salary as a single value. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 46 tokens in 1.4s, finish: stop

```sql
SELECT MAX(salary) FROM (SELECT DISTINCT salary FROM employees) s WHERE EXISTS (SELECT 1 FROM (SELECT DISTINCT salary FROM employees) t WHERE t.salary > s.salary) LIMIT 1;
```
