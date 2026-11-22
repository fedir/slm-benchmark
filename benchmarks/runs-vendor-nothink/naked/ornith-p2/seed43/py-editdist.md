# ornith-p2 / py-editdist / seed 43 / naked

## Prompt

Write a Python function `edit_distance(a, b)` returning the Levenshtein edit distance between two strings (insert, delete, replace, each cost 1). It is tested on strings of 1500 characters. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 231 tokens in 5.9s, finish: stop

```python
def edit_distance(a, b):
    if a == b:
        return 0
    if not a:
        return len(b)
    if not b:
        return len(a)
    if len(a) < len(b):
        a, b = b, a
    n, m = len(a), len(b)
    prev = list(range(m + 1))
    cur = prev[:]
    for i in range(1, n + 1):
        ai = a[i - 1]
        cur[0] = i
        for j in range(1, m + 1):
            if ai == b[j - 1]:
                cur[j] = cur[j - 1]
            else:
                cost = prev[j] + 1
                cost = min(cost, cur[j - 1] + 1)
                cur[j] = min(cost, prev[j - 1] + 1)
        prev, cur = cur, prev
    return prev[m]
```
