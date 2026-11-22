# olala-p2-q8safe / regex-semver / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^(?:0|[1-9]\\d*)\\.(?:0|[1-9]\\d*)\\.(?:0|[1-9]\\d*)$')

- 961 tokens in 10.2s, finish: stop

import re
MAJOR = r'(0|[1-9]\d*)'
MINOR = r'(0|[1-9]\d*)'
PATCH = r'(0|[1-9]\d*)'
regex = re.compile(rf'^{MAJOR}.{MINOR}.{PATCH}$', re.VERBOSE)
# but we need fullmatch so no need? Actually they said re.fullmatch. So just:
# But better:
regex = re.compile(r'^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)$')
But we need to ensure no leading zeros. So each part must match: numeric part either "0" or digits starting with non-zero digit. So each part can be either '0' or [1-9]\d*. That's exactly.

So final regex: r'^(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)$'

In Python raw string.

Thus answer in code block:

r'^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)$'

But need fullmatch: So re.fullmatch would require the entire string matches. So no need ^ and $? Actually if we use re.fullmatch, the regex must be anchored by ^ and $ implicitly? Wait re.fullmatch checks the entire string matches pattern, so you can use pattern without ^$ if you use fullmatch. But to be safe, include. But they ask "matches a version MAJOR.MINOR.PATCH where each part is non-negative integer without leading zeros". So we want pattern to be exactly that. So pattern should be something like ^MAJOR.MINOR.PATCH$ but re.fullmatch doesn't need ^ and $ but they are redundant but okay.

Thus regex: r'^(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)$'

But to match re.fullmatch, we need to use re.fullmatch, so pattern can be just (some regex) but with ^ and $ is needed? Actually re.fullmatch expects the entire string to match. So pattern must capture all characters. So pattern should be something like r'^(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)$' OR without ^$? Let's test: re.fullmatch(r'1.2.3', r'1.2.3') returns a match? Yes. So pattern r'1.2.3' works for fullmatch. So we can omit ^ and $ if using fullmatch? Actually the pattern alone can match full string. So re.fullmatch returns match if pattern matches entire string. So pattern can be r'1.2.3' for example. So to be safe, pattern should be r'^0.0.0$' etc. But fullmatch requires that pattern matches entire string; so pattern must be like r'^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)$' but ^ is optional because fullmatch checks from start. Actually re.fullmatch checks that the entire string matches the regex exactly. So it does not need ^, but pattern must match entire string. So we can just have pattern without ^$ but must match entire string. So pattern should be r'^(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)$' - ^ ensures start but not needed because fullmatch ensures it. But it's safe.

Thus final regex: r'^(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)$'

Now code block: 
```python
r'^(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)\.(?:0|[1-9]\d*)$'
``` But they want Python re syntax, which is regex literal r". So yes.

Thus answer code block only.
