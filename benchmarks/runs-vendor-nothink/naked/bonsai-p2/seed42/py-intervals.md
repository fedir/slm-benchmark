# bonsai-p2 / py-intervals / seed 42 / naked

## Prompt

Write a Python function `merge_intervals(intervals)` that takes a list of [start, end] pairs and returns the merged list of non-overlapping intervals sorted by start (intervals that touch, like [1,2] and [2,3], must be merged). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 93 tokens in 1.9s, finish: stop

```python
def merge_intervals(intervals):
    if not intervals: return []
    intervals.sort()
    res = [intervals[0]]
    for s, e in intervals[1:]:
        if s <= res[-1][1] + 1: res[-1][1] = max(res[-1][1], e)
        else: res.append([s, e])
    return res
```
