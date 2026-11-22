# olala-p2-q8safe / sql-second-salary / seed 42 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the second highest DISTINCT salary as a single value. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 530 tokens in 5.8s, finish: stop

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

Wait, but what if the question wants the second highest distinct salary? The above query may not work correctly if there are less than two distinct salaries. Let's think: How to get the second highest distinct salary? One way is to get the max, then find max less than that. But the problem says "returns the second highest DISTINCT salary as a single value". So we can do:

SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);

Or using ORDER BY and LIMIT:

SELECT salary FROM (SELECT DISTINCT salary FROM employees ORDER BY salary DESC) AS sub ORDER BY salary DESC LIMIT 1;

But that's not correct. Better approach:

SELECT salary FROM (
    SELECT DISTINCT salary FROM employees
    ORDER BY salary DESC
) AS t
LIMIT 1;

But that also is not exactly correct. Let's use:

SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;

This will skip the highest salary and get the next. For example if salaries are [100, 90, 90, 80], highest is 100, second is 90. So this query returns 90. That's correct. So the correct query is:

SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;

Yes. Let's use that. So the code is:

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

But is that correct? Let's test on sample data. Employees: id 1, salary 100, dept A. Id2 salary 90, dept B. Id3 salary 90, dept C. Id4 salary 80. So distinct salaries are 100,90,80. Highest is 100, second is 90. Query: SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1. So SELECT distinct salaries order desc, then limit 1 and offset 1: first is 100, offset 1 skips it, returns next highest, which is 90. Correct. So correct. So the SQL should be that. So the answer: 

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```
