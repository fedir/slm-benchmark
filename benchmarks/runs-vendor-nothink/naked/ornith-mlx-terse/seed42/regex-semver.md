# ornith-mlx-terse / regex-semver / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^(?:(?:0|[1-9]\\d*))(?:\\.(?:0|[1-9]\\d*))?(?:\\.(?:0|[1-9]\\d*))?$'; wrong on ['!1.2'])

- 44 tokens in 1.3s, finish: stop

```
^(?:(?:0|[1-9]\d*))(?:\.(?:0|[1-9]\d*))?(?:\.(?:0|[1-9]\d*))?$
```
