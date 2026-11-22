# ornith-p3 / py-rle / seed 42 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: TypeError: object of type 'itertools._grouper' has no len())

- 42 tokens in 1.2s, finish: stop

```python
def rle_encode(s):
    return ''.join(c + str(len(g)) for c, g in __import__('itertools').groupby(s)) if s else ''
```
