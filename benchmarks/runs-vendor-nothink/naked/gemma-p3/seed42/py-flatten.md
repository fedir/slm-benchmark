# gemma-p3 / py-flatten / seed 42 / naked

## Prompt

Write a Python function `flatten(x)` that flattens an arbitrarily nested list of integers into a flat list, keeping the order, e.g. [1,[2,[3]],4] becomes [1,2,3,4]. Nesting can be up to 5000 levels deep. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: invalid syntax)

- 65 tokens in 1.5s, finish: stop

```python
def flatten(x):
    return [item for sublist in x if isinstance(sublist, list) else sublist for item in (flatten(sublist) if isinstance(sublist, list) else [sublist])] if isinstance(x, list) else [x]
```
