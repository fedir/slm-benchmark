# olala-p2-cpu / py-intervals / seed 43 / naked

## Prompt

Write a Python function `merge_intervals(intervals)` that takes a list of [start, end] pairs and returns the merged list of non-overlapping intervals sorted by start (intervals that touch, like [1,2] and [2,3], must be merged). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 353 tokens in 5.0s, finish: stop

```python
def merge_intervals(intervals):
    intervals.sort()
    merged = []
    for interval in intervals:
        if not merged or merged[-1][1] < interval[0]:
            merged.append(interval)
        else:
            merged[-1][1] = max(merged[-1][1], interval[1])
    return merged
```

Wait the user requested exactly one code block, nothing else. My code seems correct. Let me double-check: intervals sorted, then iterate and merge overlapping. Yes. That's standard. The problem says intervals are [start, end], and touch means merge. So that's correct.

But the user wants exactly the code in a single code block, no explanations. So output should be just:

```python
def merge_intervals(intervals):
    intervals.sort()
    merged = []
    for interval in intervals:
        if not merged or merged[-1][1] < interval[0]:
            merged.append(interval)
        else:
            merged[-1][1] = max(merged[-1][1], interval[1])
    return merged
```

But wait, the original prompt says 'non-overlapping intervals sorted by start'. The code sorts the intervals first, which is good. Then merging. That's correct.

Yes. The code above is correct. So output this.
