# olala-p2 / regex-mac / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a MAC address: six pairs of hex digits (either case) separated by colons. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$')

- 988 tokens in 10.2s, finish: stop

import re
pattern = r'^([0-9A-Fa-f]{2}[:-]){5}[0-9A-Fa-f]{2}$'
re.compile(pattern).fullmatch? No wait re.fullmatch is a function, but we need a regex string. So: '^([0-9A-Fa-f]{2}:-){5}[0-9A-Fa-f]{2}$'

Wait the correct regex for six pairs of hex digits separated by colons: '([0-9A-Fa-f]{2}[-:]){5}[0-9A-Fa-f]{2}'. Actually I'd write: '^([0-9A-Fa-f]{2}[:-]){5}[0-9A-Fa-f]{2}$'

Yes, but I need to ensure it's exactly six groups? No, six pairs separated by colons: pattern: ^([0-9A-Fa-f]{2}[-:]){5}[0-9A-Fa-f]{2}$ ?

But I think better: ^([0-9A-Fa-f]{2}[-:])\2.{5}[0-9A-Fa-f]{2}$ No.

Let me think: The pattern is six groups of two hex digits separated by colons. So: ^([0-9A-Fa-f]{2}[-:])\2.{5} but that's not correct.

Better: ^([0-9A-Fa-f]{2}[-:])\2.{5}[0-9A-Fa-f]{2}$ No.

Actually a simpler regex: ^([0-9A-Fa-f]{2}[-:]){5}[0-9A-Fa-f]{2}$ is wrong because it matches five pairs separated by colons plus last pair? Actually it's six pairs, meaning six hex digits separated by colons.

The pattern should be: ^([0-9A-Fa-f]{2}[-:]){5}[0-9A-Fa-f]{2}$ but that means first 5 pairs separated by colons, then last pair alone? That doesn't match. It should be: ^([0-9A-Fa-f]{2}[:]){5}([0-9A-Fa-f]{2}[:]){2}? No.

Actually typical regex for MAC address with colons: ^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$ This matches six hex digits separated by colon, first five pairs separated by colon? Wait: ^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$ means six groups: each of the first five groups is two hex digits followed by colon, total of 5 colons, then a last group of two hex digits. So yes that matches six pairs separated by colons.

Thus the regex string: ^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$

Yes, that's correct: six groups of two hex digits separated by colon.

So the answer: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$' (or with raw strings? Use r'...')

But need to be in python re syntax. So final regex: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'

In Python regex, we also need to escape the ^ and $? Usually not if the pattern is a string. But in a raw string: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$' ensures ^ and $ anchor.

Thus output: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'

Now need to output as code block with this regex. No extra text.

So final answer is:

```regex
^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$
```

But I should use Python's re: r''? Actually the pattern should be in Python syntax: use r'pattern', but the question is to write a regex in Python re syntax. So the regex is: r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$'.

So code block containing that.
