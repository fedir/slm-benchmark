# olala-p2-q8safe / py-rle / seed 44 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 94 tokens in 1.3s, finish: stop

```python
def rle_encode(s):
    if not s:
        return ''
    res = ''
    count = 1
    prev = s[0]
    for c in s[1:]:
        if c == prev:
            count += 1
        else:
            res += prev + str(count)
            prev = c
            count = 1
    res += prev + str(count)
    return res
```
