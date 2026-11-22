# olala-p2-q8safe / regex-uuid / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex 'import re\n# But the user wants just regex, but we can\'t import inside code block.\n# Actually the instruction says: Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens.\n\nWe need the regex: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\n\nBut note: canonical UUID is 8-4-4-4-12 hex digits separated by hyphens, all lowercase. So pattern:\n\n^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\n\nBut need to test: 8 digits, 4, 4, 4, 12 digits, all hyphens.\n\nYes.\n\nAnswer: r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\n\nBut the user says "Only the regex in a code block, no explanation".\n\nThus:\n\nr\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\n\nBut the user said "exact" canonical form: 8-4-4-4-12 lowercase hex digits separated by hyphens. So that is correct.\n\nThus final output: a code block with that regex.'; wrong on ['123e4567-e89b-12d3-a456-426614174000', '00000000-0000-0000-0000-000000000000', 'ffffffff-ffff-ffff-ffff-ffffffffffff'])

- 462 tokens in 5.1s, finish: stop

import re
# But the user wants just regex, but we can't import inside code block.
# Actually the instruction says: Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens.

We need the regex: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$

But note: canonical UUID is 8-4-4-4-12 hex digits separated by hyphens, all lowercase. So pattern:

^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$

But need to test: 8 digits, 4, 4, 4, 12 digits, all hyphens.

Yes.

Answer: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

But the user says "Only the regex in a code block, no explanation".

Thus:

r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

But the user said "exact" canonical form: 8-4-4-4-12 lowercase hex digits separated by hyphens. So that is correct.

Thus final output: a code block with that regex.
