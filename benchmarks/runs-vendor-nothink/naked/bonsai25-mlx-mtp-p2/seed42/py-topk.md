# bonsai25-mlx-mtp-p2 / py-topk / seed 42 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 58 tokens in 2.6s, finish: stop

```python
def top_k_frequent(words, k):
    from collections import Counter
    count = Counter(words)
    return [w for w, _ in sorted(count.items(), key=lambda x: (-x[1], x[0]))[:k]]
```
