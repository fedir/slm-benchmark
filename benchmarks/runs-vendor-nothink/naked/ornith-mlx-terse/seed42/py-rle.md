# ornith-mlx-terse / py-rle / seed 42 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: TypeError: count() argument 1 must be str, not int)

- 42 tokens in 1.3s, finish: stop

```python
def rle_encode(s):
    return ''.join(f'{c}{n}' for c, n in enumerate(s) if n == s.count(c)) if s else ''
```
