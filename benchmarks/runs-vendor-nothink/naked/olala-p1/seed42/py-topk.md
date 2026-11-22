# olala-p1 / py-topk / seed 42 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 64 tokens in 1.0s, finish: stop

```python
from collections import Counter
def top_k_frequent(words, k):
    c=Counter(words)
    sorted_words=sorted(c.items(), key=lambda x:(-x[1],x[0]))
    return [word for word, freq in sorted_words[:k]]
```
