# olala-p2-cpu / py-twosum / seed 43 / naked

## Prompt

Write a Python function `two_sum(nums, target)` returning the two indices [i, j] with i < j whose values add up to `target`; exactly one such pair exists. It is tested with 200000 numbers, so it must be O(n). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 936 tokens in 11.9s, finish: stop

```python
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
```

But this has issue: i<j not necessarily? But since we see complement exists and we stored its index i earlier, it is valid. This O(n) but returns indices [i,j] where i is index of complement stored earlier. But the problem requires i<j, but i stored earlier, j is current index i. Actually i stored earlier index before j? Actually we iterate i from 0 to n-1, seen is dictionary. When we check for complement in seen, that means we have previous index where number = complement. So i (current) > stored index, so i<j holds. Yes. So that's correct.

But is there better? It's exactly one pair. So it's fine.

But need to ensure it returns [i,j] with i<j. The stored index is smaller. Yes.

Thus final code.
