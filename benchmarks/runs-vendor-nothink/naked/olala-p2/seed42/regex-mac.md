# olala-p2 / regex-mac / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$')

- 383 tokens in 4.0s, finish: stop

import re
print(re.compile(r'^([0-9A-Fa-f]{2}:-){5}[0-9A-Fa-f]{2}$').fullmatch) 
But the user wants regex, not compiled. Should be a single regex pattern.

The required pattern: six pairs separated by colons. So: ^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$

Yes. That matches a MAC address like 01:23:45:67:89:ab.

Check: ^ start, ([0-9A-Fa-f]{2}:){5} means five times pairs of 2 hex digits followed by colon, then final pair of 2 hex digits. Ends with $.

Thus: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'

Python syntax: The pattern: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'

Yes. No case sensitive? The {2} doesn't specify case. Hex digits can be 0-9, A-F, case doesn't matter but the pattern includes both.

Thus: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'

Return that inside a code block. The user wants "exactly one code block and nothing else". So:

```
r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'
```
