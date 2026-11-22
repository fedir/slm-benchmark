# olala-p1 / py-intervals / seed 42 / naked

## Prompt

Write a Python function `merge_intervals(intervals)` that takes a list of [start, end] pairs and returns the merged list of non-overlapping intervals sorted by start (intervals that touch, like [1,2] and [2,3], must be merged). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: unterminated string literal (detected at line 16) (no code fence))

- 1275 tokens in 12.6s, finish: stop

def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for current in intervals[1:]:
        last = merged[-1]
        if current[0] > last[1]:
            merged.append(list(current))
        elif current[1] > last[1]:
            merged[-1][1] = current[1]
        else:
            merged[-1][1] = max(last[1], current[1])
    return merged

Wait, no, that's more than needed. Actually, the standard solution:

def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for i in range(1, len(intervals)):
        if intervals[i][0] > merged[-1][1]:
            merged.append(intervals[i])
        elif intervals[i][1] > merged[-1][1]:
            merged[-1][1] = intervals[i][1]
        else:
            merged[-1][1] = max(merged[-1][1], intervals[i][1])
    return merged

But that is messy. Actually, the correct approach is: sort by start, then iterate, merging overlapping or touching intervals.

Simplify: sorted intervals, then for each, check if it overlaps with last merged interval, if yes, merge. If not, add new.

So code:

def merge_intervals(intervals):
    if not intervals: return []
    intervals.sort()
    merged = [intervals[0]]
    for s, e in intervals:
        if s > merged[-1][1]: merged.append([s, e]); continue
        merged[-1][1] = max(merged[-1][1], e)
    return merged

But note: after sorting, we check if current interval starts after the end of last merged interval. Then add new, else extend last.

But wait, the correct way: 

In a loop over sorted intervals: start from the first, then for each next interval, if current start <= merged[-1].end, then merge: update end to max(merged[-1].end, current.end). Else, append new.

So the code:

def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort()
    merged = [intervals[0]]
    for s, e in intervals:
        if s > merged[-1][1]:
            merged.append([s, e])
        else:
            merged[-1][1] = max(merged[-1][1], e)
    return merged

But this will fail for overlapping but not merging? Let's test: intervals = [[1,3], [2,4]] -> sorted is [[1,3], [2,4]]. Then first in merged is [1,3]. Next s=2 <= 3, so merge: merged[-1][1]=max(3,4)=4 => [1,4]. Then merged is [[1,4]] correct.

Another test: [[1,4],[4,5]] -> merge correctly.

But the standard solution is:

def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = []
    for s, e in intervals:
        if not merged or merged[-1][1] < s:
            merged.append([s, e])
        else:
            merged[-1][1] = max(merged[-1][1], e)
    return merged

Yes. So final code:

def merge_intervals(intervals):
    if not intervals: return []
    intervals.sort()
    merged = [intervals[0]]
    for s, e in intervals:
        if s > merged[-1][1]:
            merged.append([s, e])
        else:
            merged[-1][1] = max(merged[-1][1], e)
    return merged

Wait, but initial code: we need to sort intervals first, then iterate. The for loop: take intervals sorted, then for each (s,e) in intervals: check if s > merged[-1][1], then add else merge.

This works? Let's test: intervals = [[1,3],[2,6]] after sorting: [[1,3],[2,6]]. merged = [[1,3]]. Then next (2,6): s=2, merged[-1][1]=3, s <=3? Yes, merge: max(3,6)=6 => merged becomes [[1,6]] correct.

Thus code:

def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort()
    merged = [intervals[0]]
    for s, e in intervals:
        if s > merged[-1][1]:
            merged.append([s, e])
        else:
            merged[-1][1] = max(merged[-1][1], e)
    return merged

But this will work. So I'll output this code. Note: the code can be written more concisely.

But the code above may not handle intervals where end of first is equal to start of second (like [1,2], [2,3]) - they should merge. In the condition s > merged[-1][1], if s== merged[-1][1]+? Actually, if s <= merged[-1][1], then merge. So for touching intervals [2,3] after [1,2], s=2 <= merged[-1][1]=2 -> merged[-1][1] updated to max(2,3)=3. So merged is [[1,3]]. Correct.

Thus the code works. So output that.
