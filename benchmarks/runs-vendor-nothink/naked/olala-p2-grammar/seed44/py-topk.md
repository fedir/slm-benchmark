# olala-p2-grammar / py-topk / seed 44 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 63 tokens in 1.0s, finish: stop

```python
from collections import Counter
import heapq

def top_k_frequent(words, k):
    count = Counter(words)
    return [word for word, _ in heapq.nlargest(k, count.items(), key=lambda x: (x[1], x[0]))][:k]
```
