# olala-p2-grammar / regex-mac / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^([0-9A-Fa-f]{2}[:-]){5}[0-9A-Fa-f]{2}$'; wrong on ['!00-1A-2b-3C-4d-5E'])

- 32 tokens in 0.7s, finish: stop

```python
^([0-9A-Fa-f]{2}[:-]){5}[0-9A-Fa-f]{2}$
```
