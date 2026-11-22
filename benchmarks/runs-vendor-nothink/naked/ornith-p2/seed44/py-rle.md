# ornith-p2 / py-rle / seed 44 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 42 tokens in 1.3s, finish: stop

```python
def rle_encode(s):
    return ''.join(c + str(n) for c, n in __import__('collections').Counter(s).most_common()) if s else ''
```
