# bonsai-p2 / py-topk / seed 43 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 48 tokens in 1.1s, finish: stop

```python
def top_k_frequent(words, k):
    from collections import Counter
    c = Counter(words)
    return sorted(c.keys(), key=lambda x: (-c[x], x))[:k]
```
