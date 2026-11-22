# olala-7a1b-q6k-terse / regex-time24 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a 24-hour clock time `HH:MM` with two-digit hours 00-23 and two-digit minutes 00-59. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^([01]\\d|2[0-4]):[0-5]\\d$'; wrong on ['!24:00'])

- 31 tokens in 0.7s, finish: stop

```python
r'^([01]\d|2[0-4]):[0-5]\d$'
```
