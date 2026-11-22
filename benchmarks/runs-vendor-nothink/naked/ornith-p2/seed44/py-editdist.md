# ornith-p2 / py-editdist / seed 44 / naked

## Prompt

Write a Python function `edit_distance(a, b)` returning the Levenshtein edit distance between two strings (insert, delete, replace, each cost 1). It is tested on strings of 1500 characters. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: IndexError: list index out of range)

- 217 tokens in 5.5s, finish: stop

```python
def edit_distance(a, b):
    if a == b:
        return 0
    if len(a) < len(b):
        a, b = b, a
    n, m = len(a), len(b)
    prev = list(range(m + 1))
    curr = [0] * (m + 1)
    for i in range(1, n + 1):
        curr[0] = i
        ai = a[i - 1]
        prevdiag = prev[0]
        prev[0] = i
        for j in range(1, m + 1):
            cost = 1
            if ai == b[j - 1]:
                cost = prevdiag
            curr[j] = 1 + min(prev[j + 1], prev[j], curr[j - 1], cost)
            prevdiag = prev[j]
        prev, curr = curr, prev
    return prev[m]
```
