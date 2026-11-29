# bonsai25-p2 / py-flatten / seed 43 / naked

## Prompt

Write a Python function `flatten(x)` that flattens an arbitrarily nested list of integers into a flat list, keeping the order, e.g. [1,[2,[3]],4] becomes [1,2,3,4]. Nesting can be up to 5000 levels deep. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: RecursionError: maximum recursion depth exceeded)

- 52 tokens in 3.7s, finish: stop

```python
def flatten(x):
    res = []
    for item in x:
        if isinstance(item, list):
            res.extend(flatten(item))
        else:
            res.append(item)
    return res
```
