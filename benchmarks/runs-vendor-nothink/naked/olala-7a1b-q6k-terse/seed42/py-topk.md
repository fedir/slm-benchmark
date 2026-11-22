# olala-7a1b-q6k-terse / py-topk / seed 42 / naked

## Prompt

Write a Python function `top_k_frequent(words, k)` returning the k most frequent words as a list, ordered by frequency descending, ties broken alphabetically. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 837 tokens in 8.5s, finish: stop

```python
from collections import Counter
import heapq

def top_k_frequent(words, k):
    counter = Counter(words)
    heap = []
    for word, count in counter.items():
        heapq.heappush(heap, (-count, word))
    result = []
    while heap:
        _, word = heapq.heappop(heap)
        result.append(word)
        if len(result) == k:
            break
    return sorted(result, key=lambda x: (-counter[x], x))
``` 

Wait, but that code uses heap incorrectly. Actually, we need to sort by frequency descending and alphabetically. Let's think: We can use Counter to get frequencies, then sort by frequency descending then alphabetically. So simpler: 

```python
from collections import Counter

def top_k_frequent(words, k):
    counter = Counter(words)
    sorted_words = sorted(counter.keys(), key=lambda w: (-counter[w], w))
    return sorted_words[:k]
``` 

That should work. The second line sorts by descending count and then alphabetically. 

So final code: 

```python
from collections import Counter

def top_k_frequent(words, k):
    counter = Counter(words)
    sorted_words = sorted(counter.keys(), key=lambda w: (-counter[w], w))
    return sorted_words[:k]
``` 

But this uses sorted which is O(n log n) but for Python that's fine. Let's output this. 

However, the problem states "ordered by frequency descending, ties broken alphabetically". So for same frequency, alphabetical order. Using sorted with key lambda w: (-counter[w], w) does this. 

Thus code: 

```python
from collections import Counter

def top_k_frequent(words, k):
    counter = Counter(words)
    return [word for word, _ in sorted(counter.items(), key=lambda item: (-item[1], item[0]))[:k]]
``` 

But the code above uses list comprehension. But simpler version is:

```python
from collections import Counter

def top_k_frequent(words, k):
    counter = Counter(words)
    return [word for word, _ in sorted(counter.items(), key=lambda x: (-x[1], x[0]))[:k]]
``` 

But the problem wants the k most frequent words as list ordered by frequency descending, ties broken alphabetically. 

Testing example: words = ["i", "love", "leetcode", "i", "love", "coding"], k = 2. Counter: {'i':2, 'love':2, 'leetcode':1, 'coding':1}. Sorted by (-count, word) => 'i' and 'love' have 2 each. Then sorted alphabetically, 'i' comes before 'love'. So top_k_frequent returns ['i','love']? Actually sorted by frequency descending then alphabetical. So first 'i' then 'love'. So correct. 

Thus code:

```python
from collections import Counter

def top_k_frequent(words, k):
    counter = Counter(words)
    sorted_words = sorted(counter.items(), key=lambda x: (-x[1], x[0]))
    return [word for word, count in sorted_words[:k]]
``` 

But that is more efficient. Or simpler:

```python
from collections import Counter

def top_k_frequent(words, k):
    counter = Counter(words)
    sorted_words = sorted(counter.keys(), key=lambda w: (-counter[w], w))
    return sorted_words[:k]
```

Yes, this works. Let's use that.

Final code: 

```python
from collections import Counter

def top_k_frequent(words, k):
    counter = Counter(words)
    return sorted(counter.keys(), key=lambda w: (-counter[w], w))[:k]
``` 

Yes. Now output this.
