# olala-p2-q8safe / py-intervals / seed 44 / naked

## Prompt

Write a Python function `merge_intervals(intervals)` that takes a list of [start, end] pairs and returns the merged list of non-overlapping intervals sorted by start (intervals that touch, like [1,2] and [2,3], must be merged). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 1059 tokens in 12.1s, finish: stop

```python
def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort(key=lambda x: x[0])
    merged = []
    for start, end in intervals:
        if not merged or merged[-1][1] < start - 1:
            merged.append([start, end])
        else:
            merged[-1][1] = max(merged[-1][1], end)
    return merged
```

Wait, but this code is incorrect because merging only when start-1? Actually, the condition for merging should be if current interval's start is greater than or equal to the previous interval's end? Let's think: For intervals sorted by start, if the next interval starts at end of previous, they should merge. So condition: if intervals[i][0] <= merged[-1][1]: merge.

So code:

def merge_intervals(intervals):
    if not intervals: return []
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        last = merged[-1]
        if start <= last[1]:
            last[1] = max(last[1], end)
        else:
            merged.append([start, end])
    return merged

But the initial code may not handle if intervals is empty.

The user's problem: merge intervals like [1,2] and [2,3] merged as [1,3].

So correct code:

```python
def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort()
    merged = [intervals[0]]
    for s, e in intervals[1:]:
        last = merged[-1]
        if s <= last[1]:
            last[1] = max(last[1], e)
        else:
            merged.append((s, e))
    return merged
```

But this is not sorted by the input, but after sorting.

Better code:

```python
def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort()
    merged = [intervals[0]]
    for s, e in intervals[1:]:
        if s <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], e)
        else:
            merged.append([s, e])
    return merged
```

But the problem statement says intervals are given as [start, end]. So we need to keep them as lists or tuples?

Let's write as:

def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for s, e in intervals[1:]:
        if s <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], e)
        else:
            merged.append([s, e])
    return merged

But in this code, we are modifying the first interval? No, merged starts with the first interval. Then for each next interval, we check if its start <= merged[-1]'s end.

So final code:

```python
def merge_intervals(intervals):
    if not intervals:
        return []
    intervals.sort()
    merged = [intervals[0]]
    for s, e in intervals[1:]:
        if s <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], e)
        else:
            merged.append([s, e])
    return merged
```

But the original problem says that intervals must be sorted by start. So first we sort them.

But in code, the initial intervals may have unsorted order. So we sort.

Yes.

Now, I'll output the code in one code block.

But the code should be correct. Let's test a simple example:

intervals = [[1,3],[2,4]] -> merged should be [[1,4]]

In code:

merged = [[1,3]] then next interval [2,4], s=2 <= 3? yes. So merged[-1][1] = max(3,4) =4. So merged becomes [[1,4]]. Correct.

Another example: intervals [[1,2],[2,3]] sorted is [[1,2],[2,3]]. Then first interval [[1,2]], next [2,3]: s=2 <= 2 (yes). So update end to max(2,3) =3. merged is [[1,3]]. Correct.

So this code should work.

Thus, the code is as above. Now output in one code block.
