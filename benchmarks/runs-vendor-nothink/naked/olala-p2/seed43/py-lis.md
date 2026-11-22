# olala-p2 / py-lis / seed 43 / naked

## Prompt

Write a Python function `lis_length(nums)` returning the length of the longest STRICTLY increasing subsequence of a list of integers. It must run in O(n log n) (it will be tested with 200000 elements). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 1264 tokens in 12.7s, finish: stop

```python
import bisect

def lis_length(nums):
    tails = []
    for x in nums:
        i = bisect.bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)
```

But there is an error: the LIS algorithm usually uses binary search for O(n log n), but we need strictly increasing subsequence. The algorithm I wrote is for length of LIS (non-strictly?). Actually the standard algorithm for LIS (longest increasing subsequence) is using bisect_right and we handle strictly increasing. Let's check: For strictly increasing, we should use bisect_left but maybe correct version? Actually typical approach: maintain tails array for longest non-decreasing? Let's recall: The algorithm to find length of LIS (strict) uses bisect_left? Actually typical code:

```
def length_of_LIS(nums):
    tails = []
    for x in nums:
        i = bisect.bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)
```

This works for LIS (non-decreasing). For strictly increasing, we need to use bisect_left? Actually we need to handle strictly increasing: if we have duplicates, they cannot be part of a strictly increasing sequence. The algorithm for strictly increasing is similar but we use bisect_left? Let's test: sequence [1,2,3,2,3,4]. The LIS length is 4 (1,2,3,4). Using standard algorithm:

tails: start [].
x=1: bisect_left on [] =0, i=0, since i==len(tails) (0 == 0? Actually len(tails) before is 0? Wait, i=0, i==len(tails)=0? tails is empty -> len(tails)=0. i==len(tails) so we append -> tails=[1].
x=2: bisect_left(tails=[1], 2)=1 (since 2 >1, index=1). i=1, equal to len(tails)=1, append -> tails=[1,2]
x=3: bisect_left([1,2],3)=2, append -> tails=[1,2,3]
x=2: bisect_left([1,2,3],2)=1, not equal to len(tails)=3 -> update tails[1]=2 (since 2 is inserted at index1? Actually tails[1] = 2? Wait tails is [1,2,3], x=2: bisect_left(tails, 2) returns 1 because 2 matches index1, so tails[1] becomes 2? But tails[1] was 2. So tails becomes [1,2,3] unchanged? Actually it's same. So fine.
x=3: bisect_left([1,2,2,3]? Actually tails after previous steps becomes [1,2,3] because we updated? Wait after x=2: tails: [1,2] -> then x=2 again: tails[1] = bisect_left([1,2],2) =1 so tails[1] becomes 2? Actually tails was [1,2], x=2, bisect_left returns 1, so tails[1] becomes 2, still [1,2]. Then x=3: bisect_left([1,2],3)=2, i=2 which is len(tails)=2 -> append -> tails=[1,2,3]. Then x=4: bisect_left([1,2,3],4)=3 -> append -> tails=[1,2,3,4] length=4. So that works. Strictly increasing? Actually the algorithm for LIS (strictly increasing) works: it's standard. So code above is correct.

Thus the code is:

```python
import bisect

def lis_length(nums):
    tails = []
    for x in nums:
        i = bisect.bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)
```

But wait: The code uses `bisect_left`, which works for strictly increasing? Let's test small example: [3,2,1], length 1 (any single element). The algorithm: tails starts empty. x=3 -> i=0, append -> tails=[3]. x=2 -> bisect_left([3],2) = 0, i==0 != len(tails)=1? Actually len(tails)=1, i=0, not equal so tails[0]=2 -> tails=[2]. x=1 -> bisect_left([2],1) = 0, i=0 != len=1 so tails[0]=1 -> tails=[1]. length=1 correct.

Thus the code is correct.

But is the code O(n log n)? Yes, because each iteration does a bisect O(log n). The length of tails is at most n, but updates are O(1) per element.

Now code must be in one code block only.

Thus final answer is:

```python
import bisect

def lis_length(nums):
    tails = []
    for x in nums:
        i = bisect.bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)
```
