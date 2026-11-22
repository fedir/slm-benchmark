# olala-7a1b-q6k / py-topk / seed 42 / harness

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 69 tokens in 1.0s, finish: stop
- verifier: pass

```python
from collections import Counter

def top_k_frequent(words, k):
    count = Counter(words)
    freq_words = count.most_common()
    freq_words.sort(key=lambda x: (-x[1], x[0]))
    return [word for word, freq in freq_words[:k]]
```
