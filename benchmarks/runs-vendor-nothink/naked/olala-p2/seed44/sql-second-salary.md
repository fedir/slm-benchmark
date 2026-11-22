# olala-p2 / sql-second-salary / seed 44 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the second highest DISTINCT salary as a single value. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 417 tokens in 4.5s, finish: stop

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

But that returns second highest salary. However, the instruction: "returns the second highest DISTINCT salary as a single value". So it must be the second highest salary distinct? The table has employees with different salaries. The second highest salary is the second highest value after removing duplicates? Actually "second highest DISTINCT salary" means the second highest distinct salary in the table. So we want the second highest salary. Using LIMIT 1 OFFSET 1 after ordering descending and distinct salary. However the DISTINCT salary means we get unique salaries sorted descending. So query: SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1; But this gives second highest distinct salary. However if there are multiple employees with same salary at top, we need distinct salary. Let's write:

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

That's one line. But maybe using MAX after excluding highest? Another query: SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees); But it might be more complicated. The straightforward way: SELECT (SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees)) as second_highest. But that also works. But need distinct salary. Actually distinct salary: SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1; This selects second highest distinct salary. If there are multiple rows with same highest salary? Distinct salary means unique salaries. So the second highest distinct salary is the next after highest distinct. So yes.

Thus query:

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

But note that if there are less than 2 rows, but we assume data exists.

Thus final answer: that code block.
