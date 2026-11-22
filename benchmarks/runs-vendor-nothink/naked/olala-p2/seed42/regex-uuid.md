# olala-p2 / regex-uuid / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$')

- 853 tokens in 8.6s, finish: stop

import re
# but the instruction says to provide only regex, not import
# but the system says: reply with exactly one code block and nothing else. So we need to give regex.
# The regex for canonical UUID: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$
# Actually canonical is 8-4-4-4-12 lowercase hex digits separated by hyphens.
# So: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

But the requirement: exactly one regex in a code block. So no import. But note: The regex must match with re.fullmatch, i.e., match entire string.

Thus: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

But we need to ensure hyphens: exactly 5 hyphens. Yes.

Thus: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

But we need to be careful: the letters are lowercase hex: [0-9a-f] is lowercase? Actually a-f covers a-f. Usually [0-9a-f] matches lowercase a-f. So yes.

Thus final regex: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

Now, write exactly one code block with that regex.

But note: the requirement says "exact one code block". So just:

```regex
^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$
```

But the prompt says "write a single regular expression (Python re syntax)". So it should be a string literal? Actually re.compile would treat it as string. So we can just give regex with r prefix? The user wants Python syntax for re, but the regex pattern is same as raw string.

The pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$

But with r prefix if needed.

But we need to output only the regex inside code block, no import. So:

```regex
^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$
```

But is this valid? Let's test: The hyphens separate the parts. The first part 8 hex: [0-9a-f] 8 times: [0-9a-f]{8}. Then hyphen: then [0-9a-f]{4} then hyphen then [0-9a-f]{4} then hyphen then [0-9a-f]{4} then hyphen then [0-9a-f]{12}. That matches.

Thus answer.
