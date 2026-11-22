# ornith-p3 / regex-mac / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '(?i)(?:[0-9a-f]{2}:){5}[0-9a-f]{2}')

- 29 tokens in 1.0s, finish: stop

```
(?i)(?:[0-9a-f]{2}:){5}[0-9a-f]{2}
```
