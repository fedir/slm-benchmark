# ornith-p3 / py-editdist / seed 42 / naked

## Prompt

Write a Python function `edit_distance(a, b)` returning the Levenshtein edit distance between two strings (insert, delete, replace, each cost 1). It is tested on strings of 1500 characters. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: IndexError: list index out of range)

- 201 tokens in 4.8s, finish: stop

```python
def edit_distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    if a == b:
        return 0
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    curr = [0] * (lb + 1)
    for i in range(1, la + 1):
        curr[0] = i
        ai = a[i - 1]
        for j in range(1, lb + 1):
            cost = 0 if ai == b[j - 1] else 1
            curr[j] = min(prev[j] + 1, curr[j + 1] + 1, prev[j - 1] + cost)
        prev, curr = curr, prev
    return prev[lb]

edit_distance = edit_distance
```
