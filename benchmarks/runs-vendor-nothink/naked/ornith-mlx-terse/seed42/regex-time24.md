# ornith-mlx-terse / regex-time24 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a 24-hour clock time `HH:MM` with two-digit hours 00-23 and two-digit minutes 00-59. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '(?:(?:2[0-3])|1[0-9]|[01][0-9]|[0-5][0-9]):(?:(?:0[0-9]|1[0-9]|2[0-5])|[0-5][0-5])'; wrong on ['23:59', '!24:00'])

- 66 tokens in 1.8s, finish: stop

```
(?:(?:2[0-3])|1[0-9]|[01][0-9]|[0-5][0-9]):(?:(?:0[0-9]|1[0-9]|2[0-5])|[0-5][0-5])
```
