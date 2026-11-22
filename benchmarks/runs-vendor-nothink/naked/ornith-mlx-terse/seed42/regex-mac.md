# ornith-mlx-terse / regex-mac / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '(?i)^(?:[0-9a-fA-F]{2}:){4}[0-9a-fA-F]{2}$'; wrong on ['00:1A:2b:3C:4d:5E', 'ff:ff:ff:ff:ff:ff', '01:23:45:67:89:ab', '!00:1A:2b:3C:4d'])

- 34 tokens in 1.1s, finish: stop

```
(?i)^(?:[0-9a-fA-F]{2}:){4}[0-9a-fA-F]{2}$
```
