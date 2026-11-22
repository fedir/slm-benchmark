# gemma-mlx-terse / py-spiral / seed 42 / naked

## Prompt

Write a Python function `spiral_order(matrix)` returning the elements of a rectangular matrix (list of lists) in clockwise spiral order starting at the top-left, e.g. [[1,2],[3,4]] gives [1,2,4,3]. An empty matrix gives []. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 710 tokens in 15.6s, finish: stop

```python
def spiral_order(matrix):
    if not matrix or not matrix[0]:
        return []

    rows = len(matrix)
    cols = len(matrix[0])
    result = []

    top, bottom = 0, rows - 1
    left, right = 0, cols - 1

    while top <= bottom and left <= right:
        # Traverse Top row (Left to Right)
        for c in range(left, right + 1):
            result.append(matrix[top][c])
        top += 1

        # Traverse Right column (Top to Bottom)
        if top <= bottom:
            for r in range(top, bottom + 1):
                result.append(matrix[r][right])
            right -= 1

        # Traverse Bottom row (Right to Left)
        if top <= bottom and left <= right:
            for c in range(right, left - 1, -1):
                result.append(matrix[bottom][c])
            bottom -= 1

        # Traverse Left column (Bottom to Top)
        if top <= bottom and left <= right:
            for r in range(bottom, top - 1, -1):
                result.append(matrix[r][left])
            left += 1

    return result
```
