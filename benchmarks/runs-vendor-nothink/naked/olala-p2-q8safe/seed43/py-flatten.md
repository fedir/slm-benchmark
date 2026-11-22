# olala-p2-q8safe / py-flatten / seed 43 / naked

## Prompt

Write a Python function `flatten(x)` that flattens an arbitrarily nested list of integers into a flat list, keeping the order, e.g. [1,[2,[3]],4] becomes [1,2,3,4]. Nesting can be up to 5000 levels deep. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: RecursionError: maximum recursion depth exceeded)

- 55 tokens in 1.0s, finish: stop

```python
def flatten(x):
    result = []
    def helper(l):
        for i in l:
            if isinstance(i, list):
                helper(i)
            else:
                result.append(i)
    helper(x)
    return result
```
