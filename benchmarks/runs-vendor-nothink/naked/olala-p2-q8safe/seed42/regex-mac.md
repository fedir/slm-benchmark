# olala-p2-q8safe / regex-mac / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex "import re\nprint(re.compile(r'^([0-9A-Fa-f]{2}[-:]){5}[0-9A-Fa-f]{2}$').fullmatch)"; wrong on ['00:1A:2b:3C:4d:5E', 'ff:ff:ff:ff:ff:ff', '01:23:45:67:89:ab'])

- 119 tokens in 1.6s, finish: stop

import re
print(re.compile(r'^([0-9A-Fa-f]{2}[-:]){5}[0-9A-Fa-f]{2}$').fullmatch)
