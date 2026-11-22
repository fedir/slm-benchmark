# olala-p2 / regex-uuid / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex 'import re\nprint(re.compile(r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'))\n\nWait but the user said no imports? Actually, they ask for a single regular expression. In Python, you can write re.compile(r\'...\') but the regex itself is a pattern. The question says "Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID...". So I think they want the pattern string, not the compiled object. So the regex pattern: r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\n\nThus the code block should be that regex. So output:\n\n\'[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\'\n\nNo spaces? Use raw string.\n\nSo final code block:\n\nr\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\n\nYes.'; wrong on ['123e4567-e89b-12d3-a456-426614174000', '00000000-0000-0000-0000-000000000000', 'ffffffff-ffff-ffff-ffff-ffffffffffff'])

- 374 tokens in 4.1s, finish: stop

import re
print(re.compile(r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'))

Wait but the user said no imports? Actually, they ask for a single regular expression. In Python, you can write re.compile(r'...') but the regex itself is a pattern. The question says "Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID...". So I think they want the pattern string, not the compiled object. So the regex pattern: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

Thus the code block should be that regex. So output:

'[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}'

No spaces? Use raw string.

So final code block:

r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

Yes.
