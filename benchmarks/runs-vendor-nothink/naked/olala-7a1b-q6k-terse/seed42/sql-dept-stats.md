# olala-7a1b-q6k-terse / sql-dept-stats / seed 42 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns, for every department, the department name, the number of employees and the total salary, ordered by department name. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 37 tokens in 0.7s, finish: stop

```sql
SELECT dept, COUNT(*) AS employee_count, SUM(salary) AS total_salary 
FROM employees 
GROUP BY dept 
ORDER BY dept;
```
