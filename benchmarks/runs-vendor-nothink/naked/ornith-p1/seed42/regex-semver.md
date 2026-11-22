# ornith-p1 / regex-semver / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^(0|[1-9][0-9]*)$'; wrong on ['0.0.0', '1.2.3', '10.20.30', '100.0.1'])

- 17 tokens in 0.8s, finish: stop

```
^(0|[1-9][0-9]*)$
```
