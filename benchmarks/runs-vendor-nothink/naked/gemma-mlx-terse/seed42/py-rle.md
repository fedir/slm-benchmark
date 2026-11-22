# gemma-mlx-terse / py-rle / seed 42 / naked

## Prompt

Write a Python function `rle_encode(s)` that run-length encodes a string: each run of identical characters becomes the character followed by the run length, e.g. 'aaabcc' becomes 'a3b1c2'. The empty string gives ''. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 911 tokens in 20.2s, finish: stop

```python
def rle_encode(s):
    if not s:
        return ""
    
    encoded = []
    i = 0
    n = len(s)
    
    while i < n:
        char = s[i]
        count = 1
        j = i + 1
        while j < n and s[j] == char:
            count += 1
            j += 1
        
        encoded.append(f"{char}{count}")
        i = j
        
    return "".join(encoded)
```
