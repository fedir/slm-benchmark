# ornith-p2 / py-twosum / seed 42 / naked

## Prompt

Write a Python function `two_sum(nums, target)` returning the two indices [i, j] with i < j whose values add up to `target`; exactly one such pair exists. It is tested with 200000 numbers, so it must be O(n). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: TypeError: 'set' object is not subscriptable)

- 59 tokens in 1.7s, finish: stop

```python
def two_sum(nums, target):
    seen = set()
    for i, n in enumerate(nums):
        if target - n in seen:
            return [seen[target - n], i]
        seen.add(n)
    return None
```
