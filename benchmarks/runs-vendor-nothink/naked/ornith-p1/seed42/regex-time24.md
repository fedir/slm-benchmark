# ornith-p1 / regex-time24 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a 24-hour clock time `HH:MM` with two-digit hours 00-23 and two-digit minutes 00-59. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^(?:[01][0-9]|2[0-3]):[0-5][0-9]|24:00$'; wrong on ['!24:00'])

- 36 tokens in 1.2s, finish: stop

```
^(?:[01][0-9]|2[0-3]):[0-5][0-9]|24:00$
```
