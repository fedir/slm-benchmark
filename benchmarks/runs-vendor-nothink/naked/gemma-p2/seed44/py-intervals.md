# gemma-p2 / py-intervals / seed 44 / naked

## Prompt

Write a Python function `merge_intervals(intervals)` that takes a list of [start, end] pairs and returns the merged list of non-overlapping intervals sorted by start (intervals that touch, like [1,2] and [2,3], must be merged). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: TypeError: 'list' object is not callable)

- 108 tokens in 2.5s, finish: stop

```python
def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort()
    merged = [intervals[0]]()
    for start, end in intervals[1:]:
        current_start, current_end = merged[-1]
        if start <= current_end:
            merged[-1][1] = max(current_end, end)
        else:
            merged.append([start, end])
    return merged
```
