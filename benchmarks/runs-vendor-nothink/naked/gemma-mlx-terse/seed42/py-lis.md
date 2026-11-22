# gemma-mlx-terse / py-lis / seed 42 / naked

## Prompt

Write a Python function `lis_length(nums)` returning the length of the longest STRICTLY increasing subsequence of a list of integers. It must run in O(n log n) (it will be tested with 200000 elements). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 1298 tokens in 28.7s, finish: stop

```python
import bisect

def lis_length(nums):
    """
    Returns the length of the longest strictly increasing subsequence of nums
    in O(n log n) time.
    """
    tails = []  # tails[i] stores the smallest tail element of all increasing subsequences of length i+1
    
    for num in nums:
        # Find the insertion point 'i' for 'num' such that all elements before it are < num.
        i = bisect.bisect_left(tails, num)
        
        if i == len(tails):
            # num is larger than all current tails, extending the LIS length.
            tails.append(num)
        else:
            # num can potentially start a subsequence of length i+1 but with a smaller tail.
            # We replace the current tail (tails[i]) with num, which is smaller or equal, 
            # maintaining the same length but improving the tail value for future extensions.
            tails[i] = num
            
    return len(tails)
```
