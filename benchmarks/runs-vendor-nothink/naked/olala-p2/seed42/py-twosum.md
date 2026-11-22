# olala-p2 / py-twosum / seed 42 / naked

## Prompt

Write a Python function `two_sum(nums, target)` returning the two indices [i, j] with i < j whose values add up to `target`; exactly one such pair exists. It is tested with 200000 numbers, so it must be O(n). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 62 tokens in 1.0s, finish: stop

```python
def two_sum(nums, target):
    d = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in d:
            return [d[complement], i]
        d[num] = i
    return []
```
