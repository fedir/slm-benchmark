# bonsai-p2 / regex-semver / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^\\d+(?:\\.\\d+){2}$'; wrong on ['!01.2.3', '!1.02.3', '!1.2.03'])

- 20 tokens in 0.7s, finish: stop

```python
r'^\d+(?:\.\d+){2}$'
```
