# gemma-mlx-terse / regex-mac / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^([0-9A-Fa-f]{2}[:]){5}([0-9A-Fa-f]{2})$')

- 34 tokens in 0.8s, finish: stop

```regex
^([0-9A-Fa-f]{2}[:]){5}([0-9A-Fa-f]{2})$
```
