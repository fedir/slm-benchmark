# ornith-p2 / py-rle / seed 43 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: TypeError: object of type 'int' has no len())

- 115 tokens in 3.1s, finish: stop

```python
def rle_encode(s):
    return ''.join(c + str(len(g)) for c, g in _grouper(s))

def _grouper(s):
    if not s:
        return
    c = s[0]
    n = 1
    for x in s[1:]:
        if x == c:
            n += 1
        else:
            yield c, n
            c = x
            n = 1
    yield c, n
```
