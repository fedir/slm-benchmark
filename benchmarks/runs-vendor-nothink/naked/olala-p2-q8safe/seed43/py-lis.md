# olala-p2-q8safe / py-lis / seed 43 / naked

## Prompt

Write a Python function `lis_length(nums)` returning the length of the longest STRICTLY increasing subsequence of a list of integers. It must run in O(n log n) (it will be tested with 200000 elements). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 288 tokens in 3.6s, finish: stop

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
But we need only code, not imports? But we need bisect which is a module import. However, code snippet must be runnable. We can import bisect.

But requirement: "Reply with ONLY the code in one code block." So include import and function.

Thus:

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

That's valid. Ensure strictly increasing subsequence. Yes. It's O(n log n). So code correct.
