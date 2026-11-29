# bonsai-p2 / py-spiral / seed 43 / naked

## Prompt

Write a Python function `spiral_order(matrix)` returning the elements of a rectangular matrix (list of lists) in clockwise spiral order starting at the top-left, e.g. [[1,2],[3,4]] gives [1,2,4,3]. An empty matrix gives []. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 203 tokens in 3.7s, finish: stop

```python
def spiral_order(matrix):
    if not matrix or not matrix[0]: return []
    res, r, c, dr, dc = [], 0, 0, 1, 0
    while r < len(matrix) and c < len(matrix[0]) and dr * (r + 1 - r) >= 0:
        if c < len(matrix[0]) and matrix[r][c] is not None: res.append(matrix[r][c]); r += 1
        if r < len(matrix) and matrix[r][c] is not None: res.append(matrix[r][c]); r += 1
        if c < len(matrix[0]) and matrix[r][c] is not None: res.append(matrix[r][c]); r += 1
        if r < len(matrix) and matrix[r][c] is not None: res.append(matrix[r][c]); r += 1
        return res
```
