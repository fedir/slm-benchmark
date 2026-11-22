# olala-p2-q8safe / sql-dept-stats / seed 44 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns, for every department, the department name, the number of employees and the total salary, ordered by department name. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 39 tokens in 0.8s, finish: stop

```sql
SELECT dept AS department, COUNT(*) AS employee_count, SUM(salary) AS total_salary
FROM employees
GROUP BY dept
ORDER BY department;
```
