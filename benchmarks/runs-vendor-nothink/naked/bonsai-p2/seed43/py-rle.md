# bonsai-p2 / py-rle / seed 43 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 96 tokens in 1.9s, finish: stop

```python
def rle_encode(s):
    if not s: return ''
    res = []
    c, n = s[0], 1
    for ch in s[1:]:
        if ch == c: n += 1
        else: res.append(f"{c}{n}"); c, n = ch, 1
    res.append(f"{c}{n}")
    return ''.join(res)
```
