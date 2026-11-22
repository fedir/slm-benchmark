# olala-p2 / regex-ipv4 / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: invalid regex 'import re\npattern = r\'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$\'\nmatch = re.fullmatch(pattern, \'192.168.0.1\')\nprint(match)\n```\n\nWait I\'m mixing. The instruction: "Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation."\n\nSo just the regex. So pattern = r\'(...)\' but no need to include the whole string? Yes, the regex pattern.\n\nThe regex pattern: ^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$\n\nBut that\'s long. Let\'s see simpler:\n\nr\'^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9]|[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9]|[0-9])$\'\n\nWait that\'s confusing.\n\nSimplify: Four octets.\n\nA typical pattern: r\'^(?:[01]?\\d\\d?(?:\\.\\d{2}){3})$\'\n\nBut better:\n\nr\'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$\'\n\nBut that\'s long.\n\nActually a common regex: ^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9]|[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9]|[0-9])$\n\nSimplify further:\n\nr\'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$\'\n\nBut to be safe, maybe use:\n\nr\'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$\'\n\nBetter check each octet:\n\n0-255.\n\nNumber format:\n\n- 0-9\n- 0-255.\n\nOne octet can be like 255.\n\nA pattern: for each octet:\n\nr\'(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9]{2}|[1-9]?[0-9])\'\n\nBetter: r\'(25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?)\'\n\nActually:\n\nThe regex part for one octet: r\'(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\' but this is messy.\n\nSimplify:\n\nr\'^((25[0-5]|2[0-4][0-9]|[0-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[0-9]?[0-9])$\'\n\nWait but 0-9 is not enough: numbers like 10,255 etc.\n\nBetter:\n\nr\'^(?:[1-9]?[0-9]|[0-9]?)(?:\\.[0-9]?)?$\' no.\n\nSimplify known pattern:\n\nIPv4 regex:\n\nr\'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9]{2}|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9]{2}|[1-9]?[0-9])$\'\n\nBut more concise:\n\nr\'^((25[0-5]|2[0-4][0-9]|[0-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[0-9]?[0-9])$\'\n\nBut that might allow e.g., 256?\n\nNo: 25[0-5] is 250-255. 2[0-4][0-9] covers 200-249.\n\n012 is 12? That\'s 0-9? Actually 0-9? is not enough.\n\nBetter:\n\nr\'^((?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$\'\n\nBut too long.\n\nBetter to use a simpler one:\n\nr\'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$\'\n\nYes that seems correct.\n\nBut let\'s test:\n\n192.168.0.1:\n\noctets: 192: 192 is between 128-192? 192: 192 is 192 which is 25[0-5]? 192 is 192? 25[0-5] covers 250-255 only. 2[0-4][0-9] covers 200-249? 2[0-4][0-9] means 200-249? Actually 2[0-4] *0-9? Eg 200-249? Then 192: 192 is not 200-249 but 2[0-4][0-9] covers 200-249, not 192. Hmm.\n\nActually a typical pattern for one octet is:\n\n(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?': missing ), unterminated subpattern at position 3392 (line 106, column 1))

- 2048 tokens in 20.5s, finish: length

import re
pattern = r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$'
match = re.fullmatch(pattern, '192.168.0.1')
print(match)
```

Wait I'm mixing. The instruction: "Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation."

So just the regex. So pattern = r'(...)' but no need to include the whole string? Yes, the regex pattern.

The regex pattern: ^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$

But that's long. Let's see simpler:

r'^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9]|[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9]|[0-9])$'

Wait that's confusing.

Simplify: Four octets.

A typical pattern: r'^(?:[01]?\d\d?(?:\.\d{2}){3})$'

But better:

r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$'

But that's long.

Actually a common regex: ^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9]|[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9]|[0-9])$

Simplify further:

r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$'

But to be safe, maybe use:

r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$'

Better check each octet:

0-255.

Number format:

- 0-9
- 0-255.

One octet can be like 255.

A pattern: for each octet:

r'(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9]{2}|[1-9]?[0-9])'

Better: r'(25[0-5]|2[0-4][0-9]|[01]?[0-9]?[0-9]?)'

Actually:

The regex part for one octet: r'(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])' but this is messy.

Simplify:

r'^((25[0-5]|2[0-4][0-9]|[0-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[0-9]?[0-9])$'

Wait but 0-9 is not enough: numbers like 10,255 etc.

Better:

r'^(?:[1-9]?[0-9]|[0-9]?)(?:\.[0-9]?)?$' no.

Simplify known pattern:

IPv4 regex:

r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9]{2}|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9]{2}|[1-9]?[0-9])$'

But more concise:

r'^((25[0-5]|2[0-4][0-9]|[0-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[0-9]?[0-9])$'

But that might allow e.g., 256?

No: 25[0-5] is 250-255. 2[0-4][0-9] covers 200-249.

012 is 12? That's 0-9? Actually 0-9? is not enough.

Better:

r'^((?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$'

But too long.

Better to use a simpler one:

r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|1[0-9][0-9][0-9]|[1-9]?[0-9])$'

Yes that seems correct.

But let's test:

192.168.0.1:

octets: 192: 192 is between 128-192? 192: 192 is 192 which is 25[0-5]? 192 is 192? 25[0-5] covers 250-255 only. 2[0-4][0-9] covers 200-249? 2[0-4][0-9] means 200-249? Actually 2[0-4] *0-9? Eg 200-249? Then 192: 192 is not 200-249 but 2[0-4][0-9] covers 200-249, not 192. Hmm.

Actually a typical pattern for one octet is:

(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?
