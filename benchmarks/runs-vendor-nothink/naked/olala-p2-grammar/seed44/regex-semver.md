# olala-p2-grammar / regex-semver / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^\\d+(\\.\\d+)*\\.\\d+$'; wrong on ['!01.2.3', '!1.02.3', '!1.2.03', '!1.2', '!1.2.3.4'])

- 19 tokens in 0.6s, finish: stop

```python
r'^\d+(\.\d+)*\.\d+$'
```
