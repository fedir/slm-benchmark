# gemma-p2 / py-spiral / seed 44 / naked

## Prompt

Write a Python function `spiral_order(matrix)` returning the elements of a rectangular matrix (list of lists) in clockwise spiral order starting at the top-left, e.g. [[1,2],[3,4]] gives [1,2,4,3]. An empty matrix gives []. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: UnboundLocalError: cannot access local variable 'r' where it is not associated with a value)

- 235 tokens in 5.5s, finish: stop

```python
def spiral_order(matrix):
    if not matrix:
        return []
    result = []
    top, bottom, left, right = 0, len(matrix) - 1, 0, len(matrix[0]) - 1
    while top <= bottom and left <= right:
        for c in range(left, right + 1):
            result.append(matrix[top][c])
            top += 1
        for r in range(top, bottom + 1):
            for c in range(right, left - 1, -1):
                result.append(matrix[r][c])
        for c in range(left, right + 1):
            result.append(matrix[r][c])
            right += 1
        for r in range(bottom, top - 1, -1):
            for c in range(right, left - 1, -1):
                result.append(matrix[r][c])
                bottom += 1
    return result
```
