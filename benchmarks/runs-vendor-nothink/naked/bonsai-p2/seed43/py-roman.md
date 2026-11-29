# bonsai-p2 / py-roman / seed 43 / naked

## Prompt

Write a Python function `to_roman(n)` converting an integer 1..3999 to its Roman numeral (standard subtractive form, e.g. 4 is IV, 1994 is MCMXCIV). Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed)

- 155 tokens in 2.9s, finish: stop

```python
def to_roman(n):
    v = [1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1]
    nms = ["M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"]
    r = ""
    for i in range(len(v)):
        while n >= v[i]:
            r += nms[i]
            n -= v[i]
    return r
```
