# olala-p1 / sql-second-salary / seed 42 / naked

## Prompt

Table `employees(id INTEGER PRIMARY KEY, name TEXT, dept TEXT, salary INTEGER, manager_id INTEGER)`. Write one SQLite query that returns the second highest DISTINCT salary as a single value. Reply with ONLY the SQL query in a code block.

## Attempt 1: FAIL (hidden: the query fails: ProgrammingError: You can only execute one statement at a time.)

- 47 tokens in 0.8s, finish: stop

SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
<|im_start|><|im_start|>assistant<|channel_start|>analysis<|content|>
