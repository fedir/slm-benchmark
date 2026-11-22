# olala-p2 / py-lis / seed 44 / naked

## Prompt

Write a Python function `lis_length(nums)` returning the length of the longest STRICTLY increasing subsequence of a list of integers. It must run in O(n log n) (it will be tested with 200000 elements). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 809 tokens in 8.4s, finish: stop

```python
from bisect import bisect_left

def lis_length(nums):
    tails = []
    for num in nums:
        i = bisect_left(tails, num)
        if i == len(tails):
            tails.append(num)
        else:
            tails[i] = num
    return len(tails)
```

Wait, but this is the standard O(n log n) LIS algorithm using patience sorting, but the code may have a bug: The correct approach is to keep tails, and for each num, find the first index in tails >= num? Actually for strictly increasing, you want to find the first index where tails[i] >= num? Wait the standard algorithm for longest increasing subsequence uses bisect_left. For strictly increasing, we need to replace tails[i] = num if bisect_left returns i where tails[i-1] < num? Actually the standard algorithm for LIS length uses bisect.bisect_left and replaces the first element >= num, which gives the correct state. So the code above is correct. But let's verify: The code builds tails array, for each num: if i == len(tails), append, else replace tails[i] with num. This correctly finds LIS length. Actually it's O(n log n). So this code is correct. However the user asks for strictly increasing subsequence. This algorithm works for strictly increasing? Yes, because we use bisect_left to maintain strictly increasing tails. Actually the standard LIS algorithm uses bisect_left to get the first element >= num, so we keep strictly increasing? Let's see: tails is maintained as strictly increasing. When a new number is smaller than some elements, it replaces the first element >= it, ensuring strictly increasing. So it works for strictly increasing. So code is correct. But there is a subtlety: the bisect_left returns insertion point for num in tails to maintain sorted order. Since tails is sorted, inserting num gives strictly increasing tails because we replace the first element >= num. So yes. So code should work. Now need to output only the code block.

But the user wants the function to return length of longest strictly increasing subsequence. This code does that. So the answer is the code block. However the code uses bisect_left and bisect_left is from bisect. So we must import bisect. So code includes import. So final code:

```python
from bisect import bisect_left

def lis_length(nums):
    tails = []
    for num in nums:
        i = bisect_left(tails, num)
        if i == len(tails):
            tails.append(num)
        else:
            tails[i] = num
    return len(tails)
```

But this uses a list tails. This algorithm works in O(n log n). Let's check: For each num, bisect_left takes O(log k), where k is length of tails, which is O(n). So overall O(n log n). So it's correct.

But some may argue that we need to use bisect_right for strictly increasing? Wait standard for LIS length: We want longest strictly increasing subsequence. The tails array approach works with bisect_left for strictly increasing because we replace tails[i] with num if num < tails[i] (i.e., not appending). Actually tails[i] is the smallest possible tail of increasing subsequence of length i+1. So it's correct.

Thus code is correct. But the question says "strictly increasing subsequence", so yes.

Thus final code: one code block with the above.

Now output only the code block.
