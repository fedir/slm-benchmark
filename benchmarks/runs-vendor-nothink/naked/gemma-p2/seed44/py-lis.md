# gemma-p2 / py-lis / seed 44 / naked

## Prompt

Write a Python function `lis_length(nums)` returning the length of the longest STRICTLY increasing subsequence of a list of integers. It must run in O(n log n) (it will be tested with 200000 elements). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: TypeError: 'list' object is not callable)

- 82 tokens in 1.9s, finish: stop

```python
def lis_length(nums):
    tails = []
    for num in nums:
        import bisect
        i = bisect.bisect_left(tails, num)
        if i == len(tails()):
            tails.append(num)
        else:
            tails[i] = num
    return len(tails)
```
