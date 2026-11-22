# olala-p2-grammar / py-topk / seed 43 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 48 tokens in 0.8s, finish: stop

```python
from collections import Counter
def top_k_frequent(words, k):
    c = Counter(words)
    return sorted(c.items(), key=lambda x: (-x[1], x[0]))[:k]
```
