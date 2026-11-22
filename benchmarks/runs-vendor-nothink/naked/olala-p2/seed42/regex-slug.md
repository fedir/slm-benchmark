# olala-p2 / regex-slug / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a URL slug: lowercase letters and digits in words separated by single hyphens, with no leading, trailing or doubled hyphen. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex "import re\nprint(re.compile(r'^[a-z0-9]+(?:-[a-z0-9]+)*$'))\nbut user wants regex alone. Should be: r'^[a-z0-9]+(?:-[a-z0-9]+)*$' . Need to ensure no trailing hyphen. Yes. So final regex: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'."; wrong on ['hello', 'hello-world', 'a1-b2-c3', '2024-report', 'x'])

- 143 tokens in 1.8s, finish: stop

import re
print(re.compile(r'^[a-z0-9]+(?:-[a-z0-9]+)*$'))
but user wants regex alone. Should be: r'^[a-z0-9]+(?:-[a-z0-9]+)*$' . Need to ensure no trailing hyphen. Yes. So final regex: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'.
