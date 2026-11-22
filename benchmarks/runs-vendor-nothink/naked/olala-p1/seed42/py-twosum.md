# olala-p1 / py-twosum / seed 42 / naked

## Prompt

Write a Python function `two_sum(nums, target)` returning the two indices [i, j] with i < j whose values add up to `target`; exactly one such pair exists. It is tested with 200000 numbers, so it must be O(n). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: unterminated string literal (detected at line 14) (no code fence))

- 1261 tokens in 12.7s, finish: stop

def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

But that has no i<j guarantee if the complement is found in seen, but seen stores index before? For example: when i=0, we see num=5 and set seen[5]=0. Then later when i=1, num=5 complement=0. seen[0] is not yet there. Actually when we find complement in seen, the index stored is the index of the complement, which is earlier because we built seen on the fly. So [seen[complement], i] works because i is the current index, complement's index is less. So correct. But this uses a dictionary. However it's O(n). But can't be guaranteed that the first encountered i is before? No. It's fine.

We need to return indices as [i,j] with i<j. Since we only check for complement in earlier indices, yes. But we also need to ensure only one pair. It will be correct.

I'll write:

def two_sum(nums, target):
    d = {}
    for i, num in enumerate(nums):
        if target - num in d:
            return [d[target - num], i]
        d[num] = i
    return []

But that fails if no found. But problem says exists. So okay.

But the shortest? Use set? Let's try: for i in range(len(nums)): if (target-num) in set, then return? But order i<j? Might need to store indices separately.

The above solution with dict is standard. I think that's correct.

But the code must be O(n). Yes.

Return [seen[complement], i] ensures i>j? No because seen[complement] is index of complement which is earlier in iteration, since we only add after checking. So i < j? If seen stores index of complement earlier (i smaller) and we return [index, i] which would have index<j? Actually we return [seen[complement], i] where seen[complement] < i because complement was added to dict earlier. So the pair is [earlier index, later index]. i>j? No, i is later. So [earlier, later] which is i<j? Let's say seen[complement] = j, but j is earlier index. Actually we iterate i from 0.., so seen stores indices of earlier numbers. When we check complement, if it's in seen, we have earlier index stored. Then return [earlier, i] which is [j, i] with j < i? No, j is earlier index (i is later). So j < i. But we want i < j? Actually problem says i < j. So we need to return [j, i] where j = seen[complement] (earlier) and i is later? That would be [j, i] with j < i, so i > j, but we need i<j? Wait the problem states: "two indices [i, j] with i < j whose values add up to target". So i is smaller than j.

But in code above we have seen[complement] is earlier index (i < j?), but we return [seen[complement], i], which would have the earlier index as first element? That would be i < j? Let's analyze:

Suppose nums = [3,2,4], target = 6. We iterate:
i=0, num=3: complement=3, not in seen. seen={3:0}
i=1, num=2: complement=4, not in seen. seen={3:0,2:1}
i=2, num=4: complement=2, seen[2]=1 which is earlier (i=1). So return [1,2] which is indices [1,2] with i=1, j=2 => 1<2, correct. So algorithm returns [1,2]. So our condition i < j is satisfied because seen[complement] is the earlier index, we store earlier index first. So code is fine.

Hence solution works.

But note: we store num as key; if number repeats, it can happen that same number used twice? But problem says exactly one pair exists and numbers distinct? Not necessarily but one pair exists. If we have nums = [2,2], target = 4. Then at i=0, complement=2, seen={2:0}, no match. At i=1, complement=2, seen={2:0}, which exists. So returns [0,1] correct. Works.

Thus code works.

Thus produce:

def two_sum(nums, target):
    d = {}
    for i, num in enumerate(nums):
        if target - num in d:
            return [d[target - num], i]
        d[num] = i
    return []

But we need to handle if not found? But problem says exists. So fine.

Make code as one line? Not needed. But the requirement: "Reply with ONLY the code in one code block." So we do.

I'll write:

def two_sum(nums, target):
    d={}; for i,num in enumerate(nums): if target-num in d: return [d[target-num],i]; d[num]=i

But for readability maybe not necessary but okay. But I'll produce:

def two_sum(nums, target):
    d={}; for i,num in enumerate(nums): if target-num in d: return [d[target-num], i]; d[num]=i

Yes.

That's O(n). Let's answer.
