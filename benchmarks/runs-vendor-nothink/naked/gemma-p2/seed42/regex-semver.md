# gemma-p2 / regex-semver / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$'; wrong on ['!01.2.3', '!1.02.3', '!1.2.03'])

- 27 tokens in 0.7s, finish: stop

```regex
^\d{1,3}\.\d{1,3}\.\d{1,3}$
```
