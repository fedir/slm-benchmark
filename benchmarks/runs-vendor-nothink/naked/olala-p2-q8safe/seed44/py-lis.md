# olala-p2-q8safe / py-lis / seed 44 / naked

## Prompt

Write a Python function `lis_length(nums)` returning the length of the longest STRICTLY increasing subsequence of a list of integers. It must run in O(n log n) (it will be tested with 200000 elements). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 2048 tokens in 22.5s, finish: length

```python
from bisect import bisect_left
def lis_length(nums):
    tails = []
    for n in nums:
        i = bisect_left(tails, n)
        if i == len(tails):
            tails.append(n)
        else:
            tails[i] = n
    return len(tails)
```

But the problem requires strictly increasing subsequence. The algorithm uses bisect_left which finds the first element >= n. For strictly increasing, we need bisect_left for first element > n? Actually standard algorithm for longest increasing subsequence (non-strict) uses bisect_left. But strictly increasing subsequence requires strictly increasing, so we need to use bisect_left on tails with condition that tails[i] < n? Wait, the standard algorithm for LIS (longest increasing subsequence) uses bisect_left on non-decreasing subsequence. For strictly increasing, we need to adjust. But many solutions use bisect_left on tails with the same condition. Actually the algorithm using tails array for LIS (strict) is slightly different: we use bisect_left to find insertion point, but the element is replaced with n, and we ensure strictly increasing. I'm not entirely sure. Let's recall: The classic algorithm for longest increasing subsequence (non-strict) uses bisect_right? Let's think:

Standard approach: tails[i] is the smallest possible tail value for an increasing subsequence of length i+1. For LIS (non-strict), we use bisect_left? Actually for strictly increasing, we need bisect_left to find the position where n can be inserted to maintain strictly increasing, but the condition is that we want to ensure no equal? Actually if we have tails[i] = x, we want to find the first element in tails that is > n? Because strictly increasing means we want to place n at a position after all elements less than n, but if there are equal values we need strictly increasing which doesn't allow equal. So to find where to insert n to keep strictly increasing: we use bisect_left on tails for n but then if n is equal to tails[i] we cannot insert at same position? Actually we need to find the first element in tails that is >= n? Wait, let's recall: For LIS (strictly increasing) we use bisect_left? Let's test small case: nums = [1,3,3,4], LIS strictly increasing: [1,3,4] length 3. tails: start empty. Process 1: tails = [1]; 3: bisect_left(tails,3) = 1 (since 1 < 3, bisect_left returns 1, but tails length 1, so we append? Actually tails becomes [1,3] (since we append 3). Then 3: bisect_left(tails,3) returns index 1? Because tails[1]=3? Actually tails=[1,3], bisect_left(tails,3) returns 1 (since 3 is found at index1? Wait we need to check). Actually bisect_left returns first position where can insert element to keep sorted. tails sorted. For element 3 in [1,3], bisect_left returns 1? No, it returns 1 because index0=1<3, index1=3 ==3, bisect_left returns insertion point after 1? Actually bisect_left returns insertion point to maintain sorted. So for sorted list [1,3], insertion point for 3 is at index 1? Because 3 is equal, bisect_left returns leftmost position to insert it, which is at index 1 (since leftmost position for equal is index1? Actually [1,3], to insert 3: it already exists, insertion point is index1). So tails becomes [1,3,3]? That would be length 2? Actually standard algorithm for longest increasing subsequence (non-strict) uses bisect_left? Wait, there is confusion.

Let's recall algorithm: It's known that the algorithm using tails and binary search works for LIS (non-strict) where we allow equal elements? Or strictly? Actually the algorithm for LIS (strict) uses bisect_left? According to some sources: For longest increasing subsequence (strictly increasing) we use bisect_left for the condition that we allow equal? Let's look: Typically the algorithm is:

tails = []
for x in nums:
    idx = bisect_left(tails, x)
    if idx == len(tails): tails.append(x)
    else: tails[idx] = x
The length of tails is the length of longest increasing subsequence (non-strict). Actually I'm not sure.

Let's find example: nums = [1,3,3,4] -> non-strict LIS: [1,3,4] length3; strict LIS: [1,3,4] also length3 because 3 appears only once? Actually strictly increasing would require values strictly greater than previous. So [1,3,4] is valid. If we have [1,3,3,4], the strictly increasing subsequence length is 3: 1,3,4. So algorithm should produce 3.

Let's apply algorithm above (with bisect_left) to [1,3,3,4]:
- tails empty, append 1 -> tails=[1]
- 3: bisect_left(tails,3) returns 1 (since 1<3, insert after 1). tails length is 1, so idx=1 == len(tails)? no because len=1 so idx=1 equals len? Actually idx==len? idx=1, len=1? Wait len is 1, so idx=1 equals len? 1==1 yes, so append -> tails=[1,3]? Actually no: because len(tails)=1, idx=1 is equal to len (1) meaning we can append? In code above, if idx == len(tails): append. But we start at idx=1? Actually tails has length 1; bisect_left returns 1 because there's no element at index 1? Actually tails has one element, indexes 0. For value 3, bisect_left(tails,3) returns 1 (since 3 > 1, insertion point after 1). So idx=1, len(tails)=1 -> idx == len(tails) => yes, so append: tails becomes [1,3]? Actually we append 3 to tails, making length 2.

Now process next 3: bisect_left(tails=[1,3],3) returns 1? Since 3 is present at index1? Actually bisect_left returns index1 because 3 is at index1? Actually tails = [1,3], for value 3: bisect_left returns index1 (since 3 == tails[1]? The element at index1 is 3, so bisect_left returns 1). Now idx=1, len(tails)=2 -> idx< len, so replace tails[1] with 3? But tails[1] is 3 already? Actually tails[1] is 3 already, so replacing with 3 doesn't change.

Now process 4: bisect_left(tails=[1,3,3]? Actually tails after two steps? Let's recalc: first element 1 -> tails=[1]; second 3 -> bisect_left returns index1 because 1<3, so we inserted after 1: tails becomes [1,3]? Actually bisect_left returns idx=1 because insertion point for 3 after 1 (i.e., between 1 and 3). So tails=[1,3]. Then third element is 3: bisect_left returns 1? Actually tails=[1,3], value 3: bisect_left returns 1 because 3 is equal to tails[1], so insertion point 1. idx=1, len=2 -> replace tails[1] = 3 (already there). tails remains [1,3].

Fourth element 4: bisect_left(tails=[1,3],4) returns 2 (since 1<3<4, insert at end) idx=2 == len(tails) (len=2) => append 4 => tails=[1,3,4], length=3. So algorithm returns 3, matches LIS strictly increasing. Good.

Thus the given code uses bisect_left which works for strictly increasing? Actually algorithm works for non-strict? Let's test with non-strict: For [1,2,2,3] (non-strict LIS is 4? Actually longest increasing subsequence non-strict: 1,2,3 -> length 3, but longest non-strict is 4? Actually [1,2,2,3] has subsequence 1,2,3? length 3. Strict would be 1,2,3 length 3 as well? So same. Hmm.

Anyway code matches known LIS O(n log n) using bisect_left for strictly increasing? Actually I'm confident code is correct for LIS strictly increasing, because we use bisect_left which finds first element >= n? For strictly increasing we want n inserted at position where previous tail < n and next tail >= n? So algorithm works. So code is correct.

Thus answer code as given. However the code uses from bisect import bisect_left, that's okay.

Thus code block.
