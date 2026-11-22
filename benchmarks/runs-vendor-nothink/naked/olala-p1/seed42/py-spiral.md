# olala-p1 / py-spiral / seed 42 / naked

## Prompt

Write a Python function `spiral_order(matrix)` returning the elements of a rectangular matrix (list of lists) in clockwise spiral order starting at the top-left, e.g. [[1,2],[3,4]] gives [1,2,4,3]. An empty matrix gives []. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 187 tokens in 2.2s, finish: stop

```python
def spiral_order(matrix):
    res = []
    if not matrix: return res
    m, n = len(matrix), len(matrix[0])
    top, bottom, left, right = 0, m-1, 0, n-1
    while top <= bottom and left <= right:
        for i in range(left, right+1): res.append(matrix[top][i]); top += 1
        for i in range(top, bottom+1): res.append(matrix[i][right]); right -= 1
        if top <= bottom:
            for i in range(right, left-1, -1): res.append(matrix[bottom][i]); bottom -= 1
        if left <= right:
            for i in range(bottom, top-1, -1): res.append(matrix[i][left]); left += 1
    return res
```
