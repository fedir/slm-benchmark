# bonsai-p2 / regex-hexcolor / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a CSS hex color: '#' followed by exactly 3 or exactly 6 hex digits (case-insensitive). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^#[0-9a-fA-F]{3,6}$'; wrong on ['!#ffff', '!#12345'])

- 22 tokens in 0.7s, finish: stop

```python
r'^#[0-9a-fA-F]{3,6}$'
```
