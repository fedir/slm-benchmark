# gemma-p3 / py-spiral / seed 42 / naked

## Prompt

Write a Python function `spiral_order(matrix)` returning the elements of a rectangular matrix (list of lists) in clockwise spiral order starting at the top-left, e.g. [[1,2],[3,4]] gives [1,2,4,3]. An empty matrix gives []. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 301 tokens in 6.6s, finish: stop

```python
def spiral_order(matrix):
    if not matrix or not matrix[0]:
        return []
    rows = len(matrix)
    cols = len(matrix[0])
    result = []
    top, bottom, left, right = 0, rows - 1, 0, cols - 1
    while top <= bottom and left <= right:
        for c in range(left, right + 1):
            result.append(matrix[top][c])
        top += 1
        if top > bottom: break
        for r in range(top, bottom + 1):
            for c in range(right, left - 1, -1):
                result.append(matrix[r][c])
        right -= 1
        if left > right: break
        for c in range(right, left - 1, -1):
            for r in range(bottom, top - 1, -1):
                result.append(matrix[r][c])
        bottom -= 1
        if top > bottom: break
        for r in range(bottom, top - 1, -1):
            for c in range(left, right + 1):
                result.append(matrix[r][c])
        left += 1
        if left > right: break
```
