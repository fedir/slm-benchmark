# ornith-p2 / py-rle / seed 42 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 84 tokens in 2.3s, finish: stop

```python
def rle_encode(s):
    return ''.join(f'{c}{n}' for c, n in _rle(s).items())

def _rle(s):
    if not s:
        return {}
    counts = {}
    for c in s:
        counts[c] = counts.get(c, 0) + 1
    return counts
```
