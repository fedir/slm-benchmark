# ornith-p2 / py-editdist / seed 42 / naked

## Prompt

Write a Python function `edit_distance(a, b)` returning the Levenshtein edit distance between two strings (insert, delete, replace, each cost 1). It is tested on strings of 1500 characters. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 219 tokens in 5.4s, finish: stop

```python
def edit_distance(a, b):
    if a == b:
        return 0
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    cur = list(prev)
    for i in range(1, la + 1):
        ai = a[i - 1]
        cur[0] = i
        for j in range(1, lb + 1):
            if ai == b[j - 1]:
                cur[j] = cur[j - 1]
            else:
                v_ins = prev[j] + 1
                v_del = cur[j - 1] + 1
                v_rep = prev[j - 1] + 1
                cur[j] = min(v_ins, v_del, v_rep)
        prev, cur = cur, prev
    return prev[lb]
```
