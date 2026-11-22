# gemma-mlx-terse / py-editdist / seed 42 / naked

## Prompt

Write a Python function `edit_distance(a, b)` returning the Levenshtein edit distance between two strings (insert, delete, replace, each cost 1). It is tested on strings of 1500 characters. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 1150 tokens in 25.5s, finish: stop

```python
def edit_distance(a, b):
    m = len(a)
    n = len(b)

    # Initialize DP table (m+1 rows, n+1 columns)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases: cost of converting empty string to substring/vice versa
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j

    # Fill the table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            # Cost of substitution/match
            cost = 0 if a[i - 1] == b[j - 1] else 1

            dp[i][j] = min(
                dp[i - 1][j] + 1,        # Deletion from a
                dp[i][j - 1] + 1,        # Insertion into a
                dp[i - 1][j - 1] + cost  # Substitution/Match
            )

    return dp[m][n]
```
