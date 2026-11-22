# olala-p2-grammar / py-flatten / seed 43 / naked

## Prompt

Write a Python function `flatten(x)` that flattens an arbitrarily nested list of integers into a flat list, keeping the order, e.g. [1,[2,[3]],4] becomes [1,2,3,4]. Nesting can be up to 5000 levels deep. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: RecursionError: maximum recursion depth exceeded)

- 51 tokens in 0.9s, finish: stop

```python
def flatten(x):
    result = []
    def recurse(l):
        for i in l:
            if isinstance(i, list):
                recurse(i)
            else:
                result.append(i)
    recurse(x)
    return result
```
