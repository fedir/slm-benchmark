# ornith-p1 / regex-date / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches dates in the format YYYY-MM-DD where the month is 01-12 and the day is 01-31 (no need to check month lengths). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^(?:(?:19|20)\\d{2})-(?:(?:0[1-9]|1[0-2]))-(?:(?:0|[1-9])(?:\\d)?)$'; wrong on ['!2024-01-32', '!2024-01-00'])

- 51 tokens in 1.5s, finish: stop

```
^(?:(?:19|20)\d{2})-(?:(?:0[1-9]|1[0-2]))-(?:(?:0|[1-9])(?:\d)?)$
```
