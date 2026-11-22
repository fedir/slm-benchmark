# gemma-p3 / regex-time24 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a 24-hour clock time `HH:MM` with two-digit hours 00-23 and two-digit minutes 00-59. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '(2[0-3]|[01]?[0-9]):([0-5][0-9])'; wrong on ['!9:05'])

- 30 tokens in 0.7s, finish: stop

```regex
(2[0-3]|[01]?[0-9]):([0-5][0-9])
```
