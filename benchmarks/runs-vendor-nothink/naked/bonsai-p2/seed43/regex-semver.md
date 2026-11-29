# bonsai-p2 / regex-semver / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^(?:(?:[1-9]\\d*|0)\\.){2}(?:[1-9]\\d*|0)$')

- 38 tokens in 1.0s, finish: stop

```python
r'^(?:(?:[1-9]\d*|0)\.){2}(?:[1-9]\d*|0)$'
```
