# bonsai25-mlx-mtp-p2 / py-topk / seed 44 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 47 tokens in 2.3s, finish: stop

```python
def top_k_frequent(words, k):
    from collections import Counter
    count = Counter(words)
    return sorted(count, key=lambda w: (-count[w], w))[:k]
```
