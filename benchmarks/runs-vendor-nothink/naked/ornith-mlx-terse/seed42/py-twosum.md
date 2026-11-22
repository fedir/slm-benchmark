# ornith-mlx-terse / py-twosum / seed 42 / naked

## Prompt

Write a Python function `two_sum(nums, target)` returning the two indices [i, j] with i < j whose values add up to `target`; exactly one such pair exists. It is tested with 200000 numbers, so it must be O(n). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 114 tokens in 2.9s, finish: stop

```python
def two_sum(nums, target):
    n = len(nums)
    complements = [0] * n
    for i in range(n):
        complements[i] = target - nums[i]
    j = -1
    for i in range(n):
        j = i
        while j > i and nums[j] != complements[i]:
            j -= 1
        if j > i:
            return [i, j]
    return [0, 0]
```
