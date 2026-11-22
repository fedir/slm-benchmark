# olala-p2-q8safe / py-topk / seed 42 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 52 tokens in 0.9s, finish: stop

```python
from collections import Counter
def top_k_frequent(words, k):
    c=Counter(words)
    import heapq
    return [w for w,_ in heapq.nlargest(k,c.most_common())]
```
