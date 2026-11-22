# olala-p2-cpu / py-flatten / seed 44 / naked

## Prompt

Write a Python function `flatten(x)` that flattens an arbitrarily nested list of integers into a flat list, keeping the order, e.g. [1,[2,[3]],4] becomes [1,2,3,4]. Nesting can be up to 5000 levels deep. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: RecursionError: maximum recursion depth exceeded)

- 54 tokens in 1.7s, finish: stop

```python
def flatten(x):
    res=[]
    def dfs(l):
        for i in l:
            if isinstance(i, list):
                dfs(i)
            else:
                res.append(i)
    dfs(x)
    return res
```
