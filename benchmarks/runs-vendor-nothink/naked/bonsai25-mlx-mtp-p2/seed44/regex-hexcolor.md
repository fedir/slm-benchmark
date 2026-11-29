# bonsai25-mlx-mtp-p2 / regex-hexcolor / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a CSS hex color: '#' followed by exactly 3 or exactly 6 hex digits (case-insensitive). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^#(?:[0-9a-fA-F]{3}|[0-9a-fA-F]{6})$')

- 32 tokens in 2.0s, finish: stop

```python
^#(?:[0-9a-fA-F]{3}|[0-9a-fA-F]{6})$
```
