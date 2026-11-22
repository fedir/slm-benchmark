# ornith-p2 / regex-mac / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: invalid regex '(?:(?:[A-Fa-f0-9]{2})(?::)(?:[A-Fa-f0-9]{2}))?(?::)(?:[A-Fa-f0-9]{2})(?::)(?:[A-Fa-f0-9]{2}))?(?::)(?:[A-Fa-f0-9]{2})(?::)(?:[A-Fa-f0-9]{2})(?::)(?:[A-Fa-f0-9]{2})': unbalanced parenthesis at position 92)

- 111 tokens in 2.8s, finish: stop

```
(?:(?:[A-Fa-f0-9]{2})(?::)(?:[A-Fa-f0-9]{2}))?(?::)(?:[A-Fa-f0-9]{2})(?::)(?:[A-Fa-f0-9]{2}))?(?::)(?:[A-Fa-f0-9]{2})(?::)(?:[A-Fa-f0-9]{2})(?::)(?:[A-Fa-f0-9]{2})
```
