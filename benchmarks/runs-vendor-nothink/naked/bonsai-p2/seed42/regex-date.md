# bonsai-p2 / regex-date / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches dates in the format YYYY-MM-DD where the month is 01-12 and the day is 01-31 (no need to check month lengths). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^\\d{4}-\\d{2}(\\d{1}|0\\d)-\\d{1,2}$'; wrong on ['2024-02-29', '1999-12-31', '2000-01-01'])

- 34 tokens in 0.9s, finish: stop

```python
r'^\d{4}-\d{2}(\d{1}|0\d)-\d{1,2}$'
```
