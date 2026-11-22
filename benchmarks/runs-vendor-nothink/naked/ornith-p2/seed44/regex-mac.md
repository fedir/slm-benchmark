# ornith-p2 / regex-mac / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '(?:(?:[A-Fa-f0-9]{2})(?::(?:[A-Fa-f0-9]{2}))?){6}'; wrong on ['00:1A:2b:3C:4d:5E', 'ff:ff:ff:ff:ff:ff', '01:23:45:67:89:ab'])

- 37 tokens in 1.2s, finish: stop

```
(?:(?:[A-Fa-f0-9]{2})(?::(?:[A-Fa-f0-9]{2}))?){6}
```
