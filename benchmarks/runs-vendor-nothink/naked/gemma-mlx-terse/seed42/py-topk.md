# gemma-mlx-terse / py-topk / seed 42 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 267 tokens in 5.9s, finish: stop

```python
from collections import Counter

def top_k_frequent(words, k):
    """
    Returns the k most frequent words, ordered by frequency descending, 
    and alphabetically ascending for ties.
    """
    counts = Counter(words)
    
    # Sort by frequency (descending: -count) and then by word (ascending: word)
    # We sort the items (word, count)
    sorted_items = sorted(counts.items(), key=lambda item: (-item[1], item[0]))
    
    # Extract the top k words
    return [item[0] for item in sorted_items[:k]]
```
