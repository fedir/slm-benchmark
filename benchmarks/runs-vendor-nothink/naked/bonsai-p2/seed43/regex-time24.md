# bonsai-p2 / regex-time24 / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a 24-hour clock time `HH:MM` with two-digit hours 00-23 and two-digit minutes 00-59. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?):(?:5[0-9]|[0-4][0-9]|6[0]))$'; wrong on ['!24:00', '!12:60', '!9:05'])

- 61 tokens in 1.3s, finish: stop

```regex
^(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?):(?:5[0-9]|[0-4][0-9]|6[0]))$
```
