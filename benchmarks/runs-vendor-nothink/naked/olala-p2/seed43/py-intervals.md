# olala-p2 / py-intervals / seed 43 / naked

## Prompt

Write a Python function `merge_intervals(intervals)` that takes a list of [start, end] pairs and returns the merged list of non-overlapping intervals sorted by start (intervals that touch, like [1,2] and [2,3], must be merged). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 1322 tokens in 13.2s, finish: stop

```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = []
    for start, end in intervals:
        if not merged or merged[-1][1] < start - 1e-9:
            merged.append([start, end])
        else:
            merged[-1][1] = max(merged[-1][1], end)
    return merged
```

But the requirement is "Reply with exactly one code block and nothing else." and "Shortest correct code". However, the above code is not the shortest. There is a simpler way:

Better: Use while loops? Actually, standard solution is:

```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    res = []
    for s, e in intervals:
        if not res or res[-1][1] < s:
            res.append([s, e])
        else:
            res[-1][1] = max(res[-1][1], e)
    return res
```

But the question: merge intervals that touch (like [1,2] and [2,3]) must be merged. So condition should be if the end of current interval is greater than or equal to start of next? Actually in the code above, if intervals sorted by start, we check if merged[-1][1] < start. That would not merge touching intervals. We want to merge if intervals overlap or touch. So we need to allow merging if current.start <= previous.end? Actually if intervals touch (end of previous = start of next), they are overlapping in terms of merging: they should be merged. So condition for merging is if merged[-1][1] < start? That would not merge when end == start. Instead we need: if merged[-1][1] >= start? Let's think:

- [1,2], [2,3] should merge to [1,3].
- So we check if end of last interval >= start of next? Wait: after sorting by start, the next interval's start is >= previous start. We want to merge if current start <= previous end. Actually merging condition: if current.start <= previous.end? Because [1,2] next [2,3]: previous.end=2, current.start=2, so merge.

So condition: if intervals[i][0] < intervals[i-1][1]? No: after sorting, intervals are sorted by start. So we compare with the last merged interval. For each new interval [s, e], if last merged interval's end < s - epsilon? Actually if last merged end < s? Then no overlap. But if end >= s? Then overlapping or touching? If s <= previous end, then overlap or touch: merge.

Wait: sorted intervals: previous interval [start, end]. new interval [s, e]. If s <= end? Then they overlap or touch. Example: [1,2] and [2,3]: s=2, end=2 => s <= end -> true. So merge. So condition: if s <= merged[-1][1]: then merge.

Thus:

```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = []
    for s, e in intervals:
        if not merged or s > merged[-1][1]:
            merged.append([s, e])
        else:
            merged[-1][1] = max(merged[-1][1], e)
    return merged
```

Test: [1,2], [2,3] -> after sort: same. s=2, merged[-1][1] = 2 => s <= end? Actually condition is s > merged[-1][1] -> if s > then add new else. So if s > merged[-1][1] then add. If s <= then else: merge. So for [1,2], then [2,3]: first merged is [1,2]. Next interval s=2, merged[-1][1] = 2. Condition: s > 2? False, so else. So merge: new interval's end becomes max(2,3) =3. So result [1,3] correct.

Thus the code should be:

```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = []
    for s, e in intervals:
        if not merged or s > merged[-1][1]:
            merged.append([s, e])
        else:
            merged[-1][1] = max(merged[-1][1], e)
    return merged
```

Now this is shortest and correct. It uses sort, loop. No unnecessary epsilon? Actually we compare floats? But intervals are probably integers. But the spec: intervals are numbers? Could be floats. But condition with > vs >=? For touching we need merge. The condition s > end -> no, if s == end, it's not >, it's equal, so then else -> merges. So correct.

Thus the code is:

```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = []
    for s, e in intervals:
        if not merged or s > merged[-1][1]:
            merged.append([s, e])
        else:
            merged[-1][1] = max(merged[-1][1], e)
    return merged
```

Now check for touching: intervals [1,2], [2,3] -> s=2, merged[-1][1] =2 -> s>2 is false, else runs: merged[-1][1] = max(2,3) => [1,3] correct.

So this code works.

Thus output only the code block.

Make sure it's in exactly one code block with no other text.

So final answer: one code block with function.
