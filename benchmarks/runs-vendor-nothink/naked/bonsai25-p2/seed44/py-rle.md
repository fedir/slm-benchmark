# bonsai25-p2 / py-rle / seed 44 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 104 tokens in 6.2s, finish: stop

```python
def rle_encode(s):
    if not s:
        return ''
    result = []
    current = s[0]
    count = 1
    for char in s[1:]:
        if char == current:
            count += 1
        else:
            result.append(current + str(count))
            current = char
            count = 1
    result.append(current + str(count))
    return ''.join(result)
```
