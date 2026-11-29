# bonsai-p2 / regex-time24 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a 24-hour clock time `HH:MM` with two-digit hours 00-23 and two-digit minutes 00-59. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^(0[1-9]|2[0-3]):(5[0-9]|[1-4][0-9]|5[0-9])$'; wrong on ['00:00', '09:05', '12:30'])

- 41 tokens in 1.0s, finish: stop

```regex
^(0[1-9]|2[0-3]):(5[0-9]|[1-4][0-9]|5[0-9])$
```
