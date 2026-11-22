# ornith-p1 / py-topk / seed 42 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: closing parenthesis ')' does not match opening parenthesis '[')

- 79 tokens in 2.1s, finish: stop

```python
from collections import Counter
from heapq import nlargest

def top_k_frequent(words, k):
    counts = Counter(words)
    return [w for w, _ in nlargest(k, counts.items(), key=lambda item: (item[1], -ord(item[0][0]), ord(item[0][0])))) if k else []
```
