# ornith-p2 / py-topk / seed 43 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 46 tokens in 1.4s, finish: stop

```python
from collections import Counter

def top_k_frequent(words, k):
    counts = Counter(words)
    return sorted(words, key=lambda w: (-counts[w], w))[:k]
```
