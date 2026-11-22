# ornith-p2 / py-topk / seed 44 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 58 tokens in 1.7s, finish: stop

```python
from collections import Counter


def top_k_frequent(words, k):
    counts = Counter(words)
    return [w for w, _ in sorted(counts.items(), key=lambda x: (-x[1], x[0]))][:k]

```
