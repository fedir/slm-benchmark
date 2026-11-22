# ornith-p2 / py-lis / seed 42 / naked

## Prompt

Write a Python function `lis_length(nums)` returning the length of the longest STRICTLY increasing subsequence of a list of integers. It must run in O(n log n) (it will be tested with 200000 elements). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 203 tokens in 4.9s, finish: stop

```python
def lis_length(nums):
    tails = []
    return len(bisect(tails, nums[-1]) if nums else [])

def bisect(tails, x):
    lo, hi = 0, len(tails)
    while lo < hi:
        mid = (lo + hi) // 2
        if tails[mid] < x:
            lo = mid + 1
        else:
            hi = mid
    return lo

from bisect import bisect as _bisect
bisect = _bisect

def lis_length(nums):
    if not nums:
        return 0
    tails = [nums[0]]
    for x in nums[1:]:
        i = bisect(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)
```
