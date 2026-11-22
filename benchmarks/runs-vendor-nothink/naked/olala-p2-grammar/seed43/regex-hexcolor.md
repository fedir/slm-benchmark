# olala-p2-grammar / regex-hexcolor / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a CSS hex color: '#' followed by exactly 3 or exactly 6 hex digits (case-insensitive). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^#([A-Fa-f0-9]{3}|[A-Fa-f0-9]{6})$')

- 30 tokens in 0.7s, finish: stop

```python
^#([A-Fa-f0-9]{3}|[A-Fa-f0-9]{6})$
```
