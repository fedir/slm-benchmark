# olala-p2-cpu / sql-second-salary / seed 44 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the second highest DISTINCT salary as a single value. Reply with ONLY the SQL query in a code block.

## Attempt 1: PASS (hidden: rows match)

- 630 tokens in 8.2s, finish: stop

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

But that returns second highest salary. However, the instruction: "returns the second highest DISTINCT salary as a single value". So it could be:

SELECT (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 2 OFFSET 1) as second_highest;

But simpler: SELECT (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 2) as second_highest. But that might include duplicates.

Better: SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1.

But maybe the simplest query: SELECT (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 2) as second_highest. However, to get second highest distinct salary, we can do:

SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);

But that returns the second highest distinct salary. Actually that works.

Better: SELECT (SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees)) as second_highest;

But this is a subquery.

We can also do: SELECT salary FROM (SELECT DISTINCT salary FROM employees) ORDER BY salary DESC LIMIT 1 OFFSET 1.

So that returns the second highest distinct salary.

Thus the query:

SELECT (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 2) as second_highest;

But that returns the second salary, not necessarily distinct.

Better: SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1.

Let's test: employees: id 1 salary 100, id 2 salary 200, id3 salary 150, id4 salary 200, id5 salary 300, id6 salary 300, id7 salary 50.

Distinct salaries: 50,100,150,200,300. Highest 300. Second highest 200.

ORDER BY salary DESC: 300,200,200,150,100,50. So after 300, second highest is 200. So query SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1 returns 200.

Thus the query is:

SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;

That returns the second highest distinct salary.

So answer is that SQL.

The previous code block from user is similar but has LIMIT 2 OFFSET 1. That yields the second row in order, but may not be distinct.

Thus the correct query is:

SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;

Now ensure it returns a single value. Yes.

Thus final answer: SQL query:

SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
