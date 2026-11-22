# olala-p2-cpu / regex-uuid / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex "import re\n# but the instruction says to not include code? Wait, the user wants a Python regex. They said use re.fullmatch. So need to write regex pattern.\n\nThe canonical UUID: 8-4-4-4-12 hex digits, lowercase.\n\nThe pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\n\nBut with hyphens between groups: groups of 8,4,4,4,12 hex digits.\n\nSo: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\n\nBut note hyphens exactly in positions 1,6,11. But for re.fullmatch, fullstring must match exactly.\n\nTherefore regex: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'\n\nBut can we simplify? The hyphens are fixed.\n\nThus final regex: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\n\nBut need to escape hyphens? Actually hyphens don't need escaping inside a regex character class.\n\nThus final: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'\n\nBut is that correct? For canonical UUID in Python? The canonical form is exactly that pattern: 8 characters at start, then 4,4,4,12? Actually canonical UUID: first part 8 characters, second 4, third 4, fourth 4, last 12. Yes.\n\nThus answer is r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'"; wrong on ['123e4567-e89b-12d3-a456-426614174000', '00000000-0000-0000-0000-000000000000', 'ffffffff-ffff-ffff-ffff-ffffffffffff'])

- 576 tokens in 7.4s, finish: stop

import re
# but the instruction says to not include code? Wait, the user wants a Python regex. They said use re.fullmatch. So need to write regex pattern.

The canonical UUID: 8-4-4-4-12 hex digits, lowercase.

The pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$

But with hyphens between groups: groups of 8,4,4,4,12 hex digits.

So: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$

But note hyphens exactly in positions 1,6,11. But for re.fullmatch, fullstring must match exactly.

Therefore regex: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

But can we simplify? The hyphens are fixed.

Thus final regex: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$

But need to escape hyphens? Actually hyphens don't need escaping inside a regex character class.

Thus final: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'

But is that correct? For canonical UUID in Python? The canonical form is exactly that pattern: 8 characters at start, then 4,4,4,12? Actually canonical UUID: first part 8 characters, second 4, third 4, fourth 4, last 12. Yes.

Thus answer is r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
