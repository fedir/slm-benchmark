# gemma-p2 / py-rle / seed 43 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 134 tokens in 3.1s, finish: stop

```python
def rle_encode(s):
    if not s:
        return ""
    res = []
    i = 0
    while i < len(s):
        char = s[i]
        count = 1
        j = i + 1
        while j < len(s) and s[j] == char:
            count += 1
            j += 1
        res.append(char)
        if count > 1:
            res.append(str(count))
        i = j
    return "".join(res)
```
