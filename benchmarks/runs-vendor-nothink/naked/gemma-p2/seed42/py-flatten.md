# gemma-p2 / py-flatten / seed 42 / naked

## Prompt

Write a Python function `flatten(x)` that flattens an arbitrarily nested list of integers into a flat list, keeping the order, e.g. [1,[2,[3]],4] becomes [1,2,3,4]. Nesting can be up to 5000 levels deep. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: RecursionError: maximum recursion depth exceeded)

- 63 tokens in 1.5s, finish: stop

```python
def flatten(x):
    if isinstance(x, list):
        return [item for sublist in [flatten(item) for item in x] for item in sublist]
    return [x] if not isinstance(x, int) else [x]
```
