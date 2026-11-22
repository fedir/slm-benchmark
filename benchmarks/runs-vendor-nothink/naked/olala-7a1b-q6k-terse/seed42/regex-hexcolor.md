# olala-7a1b-q6k-terse / regex-hexcolor / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a CSS hex color: '#' followed by exactly 3 or exactly 6 hex digits (case-insensitive). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^#[0-9a-f]{3}$|^#[0-9a-f]{6}$'; wrong on ['#A1b2C3', '#1aF'])

- 31 tokens in 0.7s, finish: stop

```python
r'^#[0-9a-f]{3}$|^#[0-9a-f]{6}$'
```
