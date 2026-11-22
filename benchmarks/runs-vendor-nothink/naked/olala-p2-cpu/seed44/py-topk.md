# olala-p2-cpu / py-topk / seed 44 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 89 tokens in 2.0s, finish: stop

```python
from collections import Counter
import heapq

def top_k_frequent(words, k):
    count = Counter(words)
    heap = [(-c, w) for w, c in count.items()]
    heapq.heapify(heap)
    result = []
    while heap and len(result) < k:
        freq, w = heapq.heappop(heap)
        result.append(w)
    return result
```
