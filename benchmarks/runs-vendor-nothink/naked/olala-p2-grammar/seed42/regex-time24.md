# olala-p2-grammar / regex-time24 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a 24-hour clock time `HH:MM` with two-digit hours 00-23 and two-digit minutes 00-59. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^(0[0-9]|1[0-9]|2[0-3]):[0-5][0-9]$')

- 35 tokens in 0.7s, finish: stop

```regex
^(0[0-9]|1[0-9]|2[0-3]):[0-5][0-9]$
```
