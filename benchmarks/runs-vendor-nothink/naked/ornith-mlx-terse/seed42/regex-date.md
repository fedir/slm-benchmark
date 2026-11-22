# ornith-mlx-terse / regex-date / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches dates in the format YYYY-MM-DD where the month is 01-12 and the day is 01-31 (no need to check month lengths). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^(?:(?:19|20)\\\\d\\\\d)-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12]\\\\d|3[01])$'; wrong on ['2024-02-29', '1999-12-31', '2000-01-01'])

- 52 tokens in 1.4s, finish: stop

```
^(?:(?:19|20)\\d\\d)-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12]\\d|3[01])$
```
