# gemma-mlx-terse / py-roman / seed 42 / naked

## Prompt

Write a Python function `to_roman(n)` converting an integer 1..3999 to its Roman numeral (standard subtractive form, e.g. 4 is IV, 1994 is MCMXCIV). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: no code block defining to_roman(n))

- 802 tokens in 17.8s, finish: stop

```python
def to_roman(n: int) -> str:
    """
    Converts an integer (1-3999) to its Roman numeral representation.
    """
    if not 1 <= n <= 3999:
        raise ValueError("Input must be between 1 and 3999.")

    mapping = [
        (1000, 'M'), (900, 'CM'), (500, 'D'), (400, 'CD'), (100, 'C'),
        (90, 'XC'), (50, 'L'), (40, 'XL'), (10, 'X'), (9, 'IX'),
        (5, 'V'), (4, 'IV'), (1, 'I')
    ]

    result = []
    for value, symbol in mapping:
        while n >= value:
            result.append(symbol)
            n -= value
    
    return "".join(result)
```
