# bonsai-p2 / py-spiral / seed 44 / naked

## Prompt

Write a Python function `spiral_order(matrix)` returning the elements of a rectangular matrix (list of lists) in clockwise spiral order starting at the top-left, e.g. [[1,2],[3,4]] gives [1,2,4,3]. An empty matrix gives []. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: IndexError: list index out of range)

- 275 tokens in 4.9s, finish: stop

```python
def spiral_order(matrix):
    if not matrix or not matrix[0]: return []
    res, r, c, dr, dc = [], 0, 0, 1, 0
    while True:
        if r >= len(matrix) or c >= len(matrix[0]) or (r < len(matrix) and c < len(matrix[0]) and matrix[r][c] == 0):
            break
        res.append(matrix[r][c])
        if r < len(matrix) - 1 and c == len(matrix[0]) - 1:
            r += 1; dr = 0; dc = -1
        elif c < len(matrix[0]) - 1 and r == len(matrix) - 1:
            c -= 1; dr = -1; dc = 0
        elif r == len(matrix) - 1 and c < len(matrix[0]) - 1:
            r += 1; dr = 0; dc = 1
        elif c == len(matrix[0]) - 1 and r > 0:
            c -= 1; dr = 1; dc = 0
        else:
            r += dr; c += dc
    return res
```
