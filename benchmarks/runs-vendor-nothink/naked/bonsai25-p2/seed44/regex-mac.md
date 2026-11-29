# bonsai25-p2 / regex-mac / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^[0-9a-fA-F]{2}(:[0-9a-fA-F]{2}){5}$')

- 32 tokens in 2.7s, finish: stop

```python
^[0-9a-fA-F]{2}(:[0-9a-fA-F]{2}){5}$
```
