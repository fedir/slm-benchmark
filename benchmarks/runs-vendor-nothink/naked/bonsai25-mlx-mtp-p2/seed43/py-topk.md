# bonsai25-mlx-mtp-p2 / py-topk / seed 43 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 59 tokens in 2.7s, finish: stop

```python
def top_k_frequent(words, k):
    from collections import Counter
    counts = Counter(words)
    return [w for w, _ in sorted(counts.items(), key=lambda x: (-x[1], x[0]))[:k]]
```
