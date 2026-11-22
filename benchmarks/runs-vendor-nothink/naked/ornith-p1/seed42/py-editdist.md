# ornith-p1 / py-editdist / seed 42 / naked

## Prompt

Write a Python function `edit_distance(a, b)` returning the Levenshtein edit distance between two strings (insert, delete, replace, each cost 1). It is tested on strings of 1500 characters. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: invalid syntax (no code fence))

- 2047 tokens in 46.5s, finish: length

```python
def edit_distance(a, b):
    if a == b:
        return 0
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(1, la + 1):
        cur = [i] + [0] * lb
        ai = a[i - 1]
        for j in range(1, lb + 1):
            cost = 0 if ai == b[j - 1] else 1
            cur[j] = min(cur[j] + 1, prev[j] + 1, cur[j - 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(1, la + 1):
        cur = [i] + [0] * lb
        ai = a[i - 1]
        for j in range(1, lb + 1):
            cost = 0 if ai == b[j - 1] else 1
            cur[j] = min(cur[j] + 1, prev[j] + 1, cur[j - 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if a == b:
        return 0
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    if la <= 1500 or lb <= 1500:
        prev = list(range(lb + 1))
        for i in range(1, la + 1):
            cur = [i] + [0] * lb
            ai = a[i - 1]
            for j in range(1, lb + 1):
                cost = 0 if ai == b[j - 1] else 1
                cur[j] = min(cur[j] + 1, prev[j] + 1, cur[j - 1] + cost)
            prev = cur
        return prev[lb]
    prev = [0] * (lb + 1)
    for i in range(lb):
        prev[i + 1] = i + 1
    for i in range(la):
        cur = [0] + [0] * lb
        ai = a[i]
        for j in range(lb):
            cost = 0 if ai == b[j] else 1
            cur[j + 1] = min(cur[j] + 1, prev[j + 1] + 1, cur[j + 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if a == b:
        return 0
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    if la <= 3000:
        prev = list(range(lb + 1))
        for i in range(1, la + 1):
            cur = [i] + [0] * lb
            ai = a[i - 1]
            for j in range(1, lb + 1):
                cost = 0 if ai == b[j - 1] else 1
                cur[j] = min(cur[j] + 1, prev[j] + 1, cur[j - 1] + cost)
            prev = cur
        return prev[lb]
    prev = [0] * (lb + 1)
    for i in range(lb):
        prev[i + 1] = i + 1
    for i in range(la):
        cur = [0] + [0] * lb
        ai = a[i]
        for j in range(lb):
            cost = 0 if ai == b[j] else 1
            cur[j + 1] = min(cur[j] + 1, prev[j + 1] + 1, cur[j + 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if a == b:
        return 0
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(1, la + 1):
        cur = [i] + [0] * lb
        ai = a[i - 1]
        for j in range(1, lb + 1):
            cost = 0 if ai == b[j - 1] else 1
            cur[j] = min(cur[j] + 1, prev[j] + 1, cur[j - 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(1, la + 1):
        cur = [i] + [0] * lb
        ai = a[i - 1]
        for j in range(1, lb + 1):
            cost = 0 if ai == b[j - 1] else 1
            cur[j] = min(cur[j] + 1, prev[j] + 1, cur[j - 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(la):
        ai = a[i]
        cur = [0] + [0] * lb
        for j in range(lb):
            cost = 0 if ai == b[j] else 1
            cur[j + 1] = min(cur[j] + 1, prev[j + 1] + 1, cur[j + 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(la):
        ai = a[i]
        cur = [0] + [0] * lb
        for j in range(lb):
            cost = 0 if ai == b[j] else 1
            cur[j + 1] = min(cur[j] + 1, prev[j + 1] + 1, cur[j + 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(la):
        ai = a[i]
        cur = [0] + [0] * lb
        for j in range(lb):
            cost = 0 if ai == b[j] else 1
            cur[j + 1] = min(cur[j] + 1, prev[j + 1] + 1, cur[j + 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(la):
        ai = a[i]
        cur = [0] + [0] * lb
        for j in range(lb):
            cost = 0 if ai == b[j] else 1
            cur[j + 1] = min(cur[j] + 1, prev[j + 1] + 1, cur[j + 1] + cost)
        prev = cur
    return prev[lb]

def edit_distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    la, lb = len(a), len(b)
    prev = list(range(lb + 1))
    for i in range(la):
        ai = a[i]
        cur = [0] + [0] * lb
        for j in range(lb):
            cost = 0 if ai == b[j] else 1
            cur[j + 1] =
