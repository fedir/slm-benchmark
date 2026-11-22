# olala-p2-q8safe / regex-uuid / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex 'import re\nregex = r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\n# But that is 33 characters length? Actually:\n# The problem: "UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens." So pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\nimport re\npattern = re.compile(r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\')\n# But the regex itself is:\nregex = r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\nBut Python\'s re.fullmatch expects fullmatch, so the pattern should exactly match the whole string. So the regex to match a UUID in canonical form is:\n\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\nBut note hyphens are literal. Lowercase hex digits (0-9, a-f). 8 hex digits, then hyphen, then 4, hyphen, then 4, hyphen, then 4, hyphen, then 12 hex digits. So pattern: r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\nSo the code block: r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\nBut that might be too long. Wait the canonical UUID in RFC 4122 is 8-4-4-4-12 but actually 8-4-4-4-12? Actually RFC 4122 says UUID is 8-4-4-4-12 characters consisting of hexadecimal letters A-F and digits 0-9, with hyphens. So exactly: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$. So yes. So the regex should be: r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\nBut the user wants a single regex, and the code block with only the regex. So answer is just that regex. So the code block: r\'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$\'\nBut we need to check hyphens: exactly separated by hyphens. So hyphens are literal. So yes. So answer. I\'ll output that.'; wrong on ['123e4567-e89b-12d3-a456-426614174000', '00000000-0000-0000-0000-000000000000', 'ffffffff-ffff-ffff-ffff-ffffffffffff'])

- 868 tokens in 9.6s, finish: stop

import re
regex = r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
# But that is 33 characters length? Actually:
# The problem: "UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens." So pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$
import re
pattern = re.compile(r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$')
# But the regex itself is:
regex = r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
But Python's re.fullmatch expects fullmatch, so the pattern should exactly match the whole string. So the regex to match a UUID in canonical form is:
'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
But note hyphens are literal. Lowercase hex digits (0-9, a-f). 8 hex digits, then hyphen, then 4, hyphen, then 4, hyphen, then 4, hyphen, then 12 hex digits. So pattern: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
So the code block: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
But that might be too long. Wait the canonical UUID in RFC 4122 is 8-4-4-4-12 but actually 8-4-4-4-12? Actually RFC 4122 says UUID is 8-4-4-4-12 characters consisting of hexadecimal letters A-F and digits 0-9, with hyphens. So exactly: ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$. So yes. So the regex should be: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
But the user wants a single regex, and the code block with only the regex. So answer is just that regex. So the code block: r'^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
But we need to check hyphens: exactly separated by hyphens. So hyphens are literal. So yes. So answer. I'll output that.
