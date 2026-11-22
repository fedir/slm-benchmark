# olala-p2-q8safe / py-topk / seed 44 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 81 tokens in 1.3s, finish: stop

```python
from collections import Counter
import heapq

def top_k_frequent(words, k):
    count = Counter(words)
    heap = []
    for w, c in count.items():
        heapq.heappush(heap, (-c, w))
    res = [heapq.heappop(heap)[1] for _ in range(k)]
    return sorted(res)
```
