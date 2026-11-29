# bonsai-p2 / py-topk / seed 42 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 51 tokens in 1.1s, finish: stop

```python
def top_k_frequent(words, k):
    from collections import Counter
    c = Counter(words)
    return sorted(c.items(), key=lambda x: (-x[1], x[0]))[:k]
```
