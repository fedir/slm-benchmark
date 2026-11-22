# ornith-p2 / py-lis / seed 43 / naked

## Prompt

Write a Python function `lis_length(nums)` returning the length of the longest STRICTLY increasing subsequence of a list of integers. It must run in O(n log n) (it will be tested with 200000 elements). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: NameError: name 'bisect_right' is not defined)

- 37 tokens in 1.2s, finish: stop

```python
def lis_length(nums):
    tails = []
    return len(bisect_right(tails, nums[-1]) if nums else 0)
```
