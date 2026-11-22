# gemma-mlx-terse / py-intervals / seed 42 / naked

## Prompt

Write a Python function `merge_intervals(intervals)` that takes a list of [start, end] pairs and returns the merged list of non-overlapping intervals sorted by start (intervals that touch, like [1,2] and [2,3], must be merged). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 1116 tokens in 24.7s, finish: stop

```python
def merge_intervals(intervals):
    if not intervals:
        return []

    # Sort the intervals based on the starting point
    intervals.sort(key=lambda x: x[0])

    merged = []
    current_start, current_end = intervals[0]

    for i in range(1, len(intervals)):
        next_start, next_end = intervals[i]

        # Check for overlap or touching (next_start <= current_end)
        if next_start <= current_end:
            # Merge: update the current_end to be the maximum of the two endpoints
            current_end = max(current_end, next_end)
        else:
            # No overlap: finalize the current merged interval and start a new one
            merged.append([current_start, current_end])
            current_start, current_end = next_start, next_end

    # Append the last processed interval
    merged.append([current_start, current_end])
    return merged
```
