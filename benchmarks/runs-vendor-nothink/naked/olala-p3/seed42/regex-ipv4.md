# olala-p3 / regex-ipv4 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: invalid regex "import re\nregex = r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'\nBut we can make it shorter: \n\nr'^((25[0-5]|2[0-4]\\d|[01]?\\d?\\d)\\.){3}(25[0-5]|2[0-4]\\d|[01]?\\d?\\d)$'\n\nBut we need to ensure decimal numbers from 0-255. So each part: 255, 254, ... 0.\n\nWe can use:\nr'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?))\\.){3}((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.)?$'\n\nSimplify: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?))\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'\n\nBut that still includes dots.\n\nWe want: ^((25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9])$\n\nBut it's not correct. Actually we need to match a single number like 255, 256 not allowed. \n\nRegular expression: r'^((25[0-5]|2[0-4]\\d|[01]?\\d\\d?)\\.){3}(25[0-5]|2[0-4]\\d|[01]?\\d\\d?)$'\n\nBut that doesn't work.\n\nI need to write a correct regex. The standard regex for IPv4 is: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'\n\nBetter: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'\n\nBut we need to avoid the trailing dot. Actually fullmatch expects the whole string. So:\n\nr'^((25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?))\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?)$'\n\nActually the pattern should be:\n\nr'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?))\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'\n\nBut we need to make sure each part is 1-3 digits. So the third alternative should be [01]?[0-9]?[0-9]?\n\nBut this is getting messy.\n\nThe simplest is: r'^((25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})\\.){3}(25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})$'\n\nThis means each octet: 25[0-5] (250-255), 2[0-4][0-9] (200-249), [01]?\\d{1,2} (0-199 or 200-255? Actually [01]?\\d{1,2} can be from 0-99 with first digit 0 or 1 maybe. Actually [01]? means optional digit 0 or 1. Then \\d{1,2} two digits.\n\nBetter: r'^((25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})\\.){3}(25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})$'\n\nBut there's a better pattern: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?))\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'\n\nI'll go with r'^((25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})\\.){3}(25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})$'\n\nBut we need to ensure that the last part is 4 octets.\n\nI think we need: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?))\\.(?:\\25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?))\\.(?:\\25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?))\\.(?:\\25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?)$'\n\nBut not.\n\nActually the standard regex is: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9])$'\n\nBut we need to remove the extra dots.\n\nActually a more straightforward pattern: r'^((25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})\\.){3}(25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})$'\n\nLet's test: 192.168.1.1 matches? 192: 25[0-5] no, 2[0-4][0-9]? 192 is 2? 2[0-4] is 2 to 4 so 200-249, but 192 is 192, which is 25[0-5] no. Actually 192 is 2[0-4][0-9]? no. 192 = [01]?\\d{1,2} -> 0 or 1 optional, then \\d{1,2} so 192 = 1 optional, 192 is two digits: yes. So 192 matches? 192: 192: [01]? is 0 or 1, \\d{1,2} matches 192: yes. So 192 matches. So it works.\n\nThus I'll use: r'^((25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})\\.){3}(25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})$'\n\nBut that's not correct because 25[0-5] covers 250-255, and 2[0-4][0-9] covers 200-249. And [01]?\\d{1,2} covers 0-199? Actually [01]? optional 0 or 1, then \\d{1,2} covers 0-99 or 100-199? Actually that can produce numbers like 99 or 100 etc. That's okay.\n\nThus final answer: r'^((25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})\\.){3}(25[0-5]|2[0-4][0-9]|[01]?\\d{1,2})$'\n\nBut": unbalanced parenthesis at position 348 (line 10, column 46))

- 2048 tokens in 20.6s, finish: length

import re
regex = r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'
But we can make it shorter: 

r'^((25[0-5]|2[0-4]\d|[01]?\d?\d)\.){3}(25[0-5]|2[0-4]\d|[01]?\d?\d)$'

But we need to ensure decimal numbers from 0-255. So each part: 255, 254, ... 0.

We can use:
r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?))\.){3}((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.)?$'

Simplify: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?))\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'

But that still includes dots.

We want: ^((25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9])$

But it's not correct. Actually we need to match a single number like 255, 256 not allowed. 

Regular expression: r'^((25[0-5]|2[0-4]\d|[01]?\d\d?)\.){3}(25[0-5]|2[0-4]\d|[01]?\d\d?)$'

But that doesn't work.

I need to write a correct regex. The standard regex for IPv4 is: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'

Better: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'

But we need to avoid the trailing dot. Actually fullmatch expects the whole string. So:

r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?))\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?)$'

Actually the pattern should be:

r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?))\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'

But we need to make sure each part is 1-3 digits. So the third alternative should be [01]?[0-9]?[0-9]?

But this is getting messy.

The simplest is: r'^((25[0-5]|2[0-4][0-9]|[01]?\d{1,2})\.){3}(25[0-5]|2[0-4][0-9]|[01]?\d{1,2})$'

This means each octet: 25[0-5] (250-255), 2[0-4][0-9] (200-249), [01]?\d{1,2} (0-199 or 200-255? Actually [01]?\d{1,2} can be from 0-99 with first digit 0 or 1 maybe. Actually [01]? means optional digit 0 or 1. Then \d{1,2} two digits.

Better: r'^((25[0-5]|2[0-4][0-9]|[01]?\d{1,2})\.){3}(25[0-5]|2[0-4][0-9]|[01]?\d{1,2})$'

But there's a better pattern: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?))\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'

I'll go with r'^((25[0-5]|2[0-4][0-9]|[01]?\d{1,2})\.){3}(25[0-5]|2[0-4][0-9]|[01]?\d{1,2})$'

But we need to ensure that the last part is 4 octets.

I think we need: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?))\.(?:\25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?))\.(?:\25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?))\.(?:\25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?)$'

But not.

Actually the standard regex is: r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9])$'

But we need to remove the extra dots.

Actually a more straightforward pattern: r'^((25[0-5]|2[0-4][0-9]|[01]?\d{1,2})\.){3}(25[0-5]|2[0-4][0-9]|[01]?\d{1,2})$'

Let's test: 192.168.1.1 matches? 192: 25[0-5] no, 2[0-4][0-9]? 192 is 2? 2[0-4] is 2 to 4 so 200-249, but 192 is 192, which is 25[0-5] no. Actually 192 is 2[0-4][0-9]? no. 192 = [01]?\d{1,2} -> 0 or 1 optional, then \d{1,2} so 192 = 1 optional, 192 is two digits: yes. So 192 matches? 192: 192: [01]? is 0 or 1, \d{1,2} matches 192: yes. So 192 matches. So it works.

Thus I'll use: r'^((25[0-5]|2[0-4][0-9]|[01]?\d{1,2})\.){3}(25[0-5]|2[0-4][0-9]|[01]?\d{1,2})$'

But that's not correct because 25[0-5] covers 250-255, and 2[0-4][0-9] covers 200-249. And [01]?\d{1,2} covers 0-199? Actually [01]? optional 0 or 1, then \d{1,2} covers 0-99 or 100-199? Actually that can produce numbers like 99 or 100 etc. That's okay.

Thus final answer: r'^((25[0-5]|2[0-4][0-9]|[01]?\d{1,2})\.){3}(25[0-5]|2[0-4][0-9]|[01]?\d{1,2})$'

But
