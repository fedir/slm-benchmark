# olala-p2 / regex-mac / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$')

- 716 tokens in 7.4s, finish: stop

import re
# but must be single line? The user said: "Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons."
So the regex: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'
But they want a Python re syntax. However fullmatch expects whole string. The regex should match from start to end. So:

r'^([0-9A-Fa-f]{2}([-])?){5}[0-9A-Fa-f]{2}$'? No, colon separated pairs. Typically: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$' but note colon at end? The requirement: six pairs separated by colons. So pattern: 6 pairs, each pair 2 hex digits, separated by colon: e.g. 01:23:45:67:89:ab. That's 5 colons. So pattern: r'([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}'. But fullmatch requires whole string matches, so need ^ and $. So: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'.

But user: "six pairs of hex digits (either case) separated by colons." So 2 hex digits, colon, then 2, etc. six pairs means 12 digits. So regex: ^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$.

In Python re: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'

But Python syntax doesn't like uppercase A-F? Actually allowed: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$' works.

But they want only the regex, no import. So: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'.

However note that [0-9A-Fa-f] is the same as [0-9A-F] with a-f included. That's fine. So answer is that. But maybe need to escape backslashes? No.

The user says: "Reply with ONLY the regex in a code block, no explanation."

Thus:

```python
r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'
```

But the user wants re syntax? In Python it's string literal? Actually Python uses raw strings: 'r' prefix. So code block should be:

`r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'`

But must be in Python's re syntax? Actually re syntax uses raw string: r... So correct.

Thus final code block:
