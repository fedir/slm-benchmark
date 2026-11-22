# olala-p2-q8safe / regex-slug / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a URL slug: lowercase letters and digits in words separated by single hyphens, with no leading, trailing or doubled hyphen. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^[a-z0-9]+(?:-[a-z0-9]+)*$')

- 331 tokens in 3.9s, finish: stop

import re
regex = r'^[a-z0-9]+(?:-[a-z0-9]+)*$'
# But the requirement is a single regex using re.fullmatch. The above is full match? It ensures the entire string matches. However, the question: URL slug: lowercase letters and digits in words separated by single hyphens, no leading trailing or double hyphen. That would be ^[a-z0-9]+(?:-[a-z0-9]+)*$ which ensures words separated by single hyphen, no double hyphen. That matches. So code block with that. But note, need re module? The regex alone is given. So output regex string.

Thus: regex = r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

But need to use fullmatch? The regex itself ensures full string match. Yes.

So code block:

r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

But double hyphens not allowed, and hyphens only single, and no leading/trailing. This matches: starts with one or more letters/digits, then zero or more (a hyphen + one or more letters/digits). So hyphens only between words, not at ends. Good.

Thus output: 

```regex
r'^[a-z0-9]+(?:-[a-z0-9]+)*$'
```
