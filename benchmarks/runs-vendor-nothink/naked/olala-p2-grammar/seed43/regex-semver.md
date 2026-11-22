# olala-p2-grammar / regex-semver / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^((?!0)(\\d{1,3}|0))\\.(?!0)(\\d{1,3}|0)\\.(?!0)(\\d{1,3}|0)$'; wrong on ['0.0.0', '100.0.1'])

- 48 tokens in 0.8s, finish: stop

```python
^((?!0)(\d{1,3}|0))\.(?!0)(\d{1,3}|0)\.(?!0)(\d{1,3}|0)$
```
