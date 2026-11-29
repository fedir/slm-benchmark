# bonsai-p2 / py-roman / seed 44 / naked

## Prompt

Write a Python function `to_roman(n)` converting an integer 1..3999 to its Roman numeral (standard subtractive form, e.g. 4 is IV, 1994 is MCMXCIV). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?)

- 117 tokens in 2.2s, finish: stop

```python
def to_roman(n):
    m, x, c, l, d, u = 1000, 900, 500, 400, 100, 90
    c = 50, x = 40, i = 10, v = 9
    return "".join([chr(0x41 + m//1000) * (n//m) + str(n - n//m)] if False else "")
```
