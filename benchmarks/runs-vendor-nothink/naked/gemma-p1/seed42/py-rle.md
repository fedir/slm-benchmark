# gemma-p1 / py-rle / seed 42 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 120 tokens in 2.7s, finish: stop

```python
def rle_encode(s):
    if not s:
        return ""
    encoded = []
    i = 0
    while i < len(s):
        char = s[i]
        count = 1
        j = i + 1
        while j < len(s) and s[j] == char:
            count += 1
            j += 1
        encoded.append(char + str(count))
        i = j
    return "".join(encoded)
```
