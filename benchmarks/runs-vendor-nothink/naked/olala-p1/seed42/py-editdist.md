# olala-p1 / py-editdist / seed 42 / naked

## Prompt

Write a Python function `edit_distance(a, b)` returning the Levenshtein edit distance between two strings (insert, delete, replace, each cost 1). It is tested on strings of 1500 characters. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: no code block defining edit_distance(a, b))

- 950 tokens in 9.7s, finish: stop

def edit_distance(a, b):
    m = len(a)
    n = len(b)
    dp = [[0] * (n+1) for _ in range(m+1)]
    for i in range(m+1): dp[i][0] = i; for j in range(n+1): dp[0][j] = j
    for i in range(1, m+1):
        for j in range(1, n+1):
            if a[i-1] == b[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = min(dp[i-1][j]-1, dp[i][j-1]-1, dp[i-1][j-1]+1)
    return dp[m][n]

But this uses DP which is correct but not shortest, but the answer requested is one code block with correct code. Let me try to implement DP correctly and as short as possible.

Alternative: use dynamic programming with loops. But I can do:

def edit_distance(a,b):
    m=len(a);n=len(b);d=[0]*(n+1); d[0]=0; for i in range(m+1): d[i]=i; for j in range(1,n+1): d[j]=j; for i in range(1,m+1): for j in range(1,n+1): if a[i-1]==b[j-1]: d[j]+=d[i-1]; else:d[j]=min(d[j-1],d[j],d[i][j-1])? Not exactly.

But simplest is to implement DP with O(m*n). I'll implement correctly:

def edit_distance(a, b):
    m, n = len(a), len(b)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(m+1): dp[i][0]=i; for j in range(n+1): dp[0][j]=j
    for i in range(1,m+1):
        for j in range(1,n+1):
            if a[i-1]==b[j-1]: dp[i][j]=dp[i-1][j-1]
            else: dp[i][j]=min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])+1
    return dp[m][n]

Yes. So final code block:

```python
def edit_distance(a,b):
    m,n=len(a),len(b)
    dp=[[0]*(n+1) for _ in range(m+1)]
    for i in range(m+1): dp[i][0]=i; for j in range(n+1): dp[0][j]=j
    for i in range(1,m+1):
        for j in range(1,n+1):
            if a[i-1]==b[j-1]: dp[i][j]=dp[i-1][j-1]
            else: dp[i][j]=min(dp[i-1][j],dp[i][j-1],dp[i-1][j-1])+1
    return dp[m][n]
```

But it's a bit long, but correct. Let's check: yes it's correct. The cost is 1 for replace, insert, delete.

But there's a mistake in the else: when characters not equal, min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) +1. This is correct for cost 1. So code is correct.

But maybe there's a shorter way. But given the constraints, I'll go with this.
