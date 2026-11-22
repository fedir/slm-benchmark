# gemma-p1 / py-roman / seed 42 / naked

## Prompt

Write a Python function `to_roman(n)` converting an integer 1..3999 to its Roman numeral (standard subtractive form, e.g. 4 is IV, 1994 is MCMXCIV). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 138 tokens in 3.0s, finish: stop

```python
def to_roman(n):
    val = [1000, 500, 400, 100, 50, 40, 10, 9, 5, 4, 1]
    sym = ["M", "D", "CD", "C", "L", "XL", "X", "IX", "V", "IV", "I"]
    res = ""
    for v, s in zip(val, sym):
        while n >= v:
            res += s
            n -= v
    return res
```
