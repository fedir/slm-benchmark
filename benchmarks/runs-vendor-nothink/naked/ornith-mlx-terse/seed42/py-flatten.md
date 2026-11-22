# ornith-mlx-terse / py-flatten / seed 42 / naked

## Prompt

Write a Python function `flatten(x)` that flattens an arbitrarily nested list of integers into a flat list, keeping the order, e.g. [1,[2,[3]],4] becomes [1,2,3,4]. Nesting can be up to 5000 levels deep. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 64 tokens in 1.8s, finish: stop

```python
def flatten(x):
    out = []
    stack = [x]
    while stack:
        top = stack.pop()
        if isinstance(top, list):
            stack.extend(reversed(top))
        else:
            out.append(top)
    return out
```
