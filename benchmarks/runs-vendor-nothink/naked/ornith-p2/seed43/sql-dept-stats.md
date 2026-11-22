# ornith-p2 / sql-dept-stats / seed 43 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns, for every department, the department name, the number of employees and the total salary, ordered by department name. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: the query fails: OperationalError: no such table: departments)

- 53 tokens in 1.6s, finish: stop

```sql
SELECT d.name, COUNT(e.id) AS num_employees, SUM(e.salary) AS total_salary
FROM departments d
LEFT JOIN employees e ON e.dept = d.name
GROUP BY d.name
ORDER BY d.name;
```
