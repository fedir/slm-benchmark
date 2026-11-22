# olala-p3 / py-twosum / seed 42 / naked

## Prompt

Write a Python function `two_sum(nums, target)` returning the two indices [i, j] with i < j whose values add up to `target`; exactly one such pair exists. It is tested with 200000 numbers, so it must be O(n). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: unterminated string literal (detected at line 20) (no code fence))

- 661 tokens in 6.9s, finish: stop

def two_sum(nums, target):
    d={}
    for i, num in enumerate(nums):
        if target - num in d:
            return [d[target - num], i]
        d[num]=i
    return []

But wait, this has a bug: it uses i, but it requires the indices to be in order i<j. The problem states i < j but returns [i,j] indices. The above code could return [d[target-num], i] where i is the current index and d[target-num] is an earlier index. So i < j? Actually, we check for target-num in d before updating. So d[target-num] is from a previous index, so returns [i, d[target-num]] where i is current index and d[target-num] is previous. So i > j? Actually we are checking for current index i. The dictionary stores indices from previous elements only. So we don't need to check if the current index is smaller or not because we only have indices from previous elements. Let's test: nums = [2,7,11,15], target=9. For i=0, num=2, check target - num =7. Not in dict. Add 2:0. i=1, num=7, check target-7=2, which is in dict at index0. Return [0,1], correct.

But the problem says exactly one pair. So we can use hash map. Code must be O(n). So:

def two_sum(nums, target):
    d=set()
    for i,num in enumerate(nums):
        if target-num in d:
            return [d[target-num], i]
        d.add(num)
    return []
But that doesn't store indices? Wait, if we store num, we lose index. Need to store index. So use dict. So:

def two_sum(nums, target):
    d={}; for i,num in enumerate(nums):
        if target-num in d:
            return [d[target-num], i]
        d[num]=i
    return []

This matches O(n) time. But need i<j? The code ensures because we store indices of previous numbers. So correct.

But the problem says i<j but code returns [d[target-num], i]. This is i and index stored earlier. So i < j if we consider stored index and current i? Actually stored index is from previous elements, so stored index < current i. So indices are stored before current, so stored index < current. So returns [d, i] where d < i. So order is [stored, current] which is i stored is smaller. So correct.

But the code expects exactly one pair. So use:

def two_sum(nums, target):
    seen={}; for i,num in enumerate(nums):
        if target-num in seen:
            return [seen[target-num], i]
        seen[num]=i
    return []

Yes. This solves. So final code.
