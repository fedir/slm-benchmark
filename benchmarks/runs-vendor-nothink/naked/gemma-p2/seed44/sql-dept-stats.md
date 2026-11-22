# gemma-p2 / sql-dept-stats / seed 44 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns, for every department, the department name, the number of employees and the total salary, ordered by department name. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 33 tokens in 0.8s, finish: stop

```sqlite
SELECT dept, count(*) AS num_employees, sum(salary) AS total_salary FROM employees GROUP BY dept ORDER BY dept;
```
