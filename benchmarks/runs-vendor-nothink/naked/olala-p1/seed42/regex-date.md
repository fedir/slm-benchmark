# olala-p1 / regex-date / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches dates in the format YYYY-MM-DD where the month is 01-12 and the day is 01-31 (no need to check month lengths). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex 'import re\npattern = r\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$\'\nprint(pattern)\n```\n\nWait the user wants only the regex. The regex should match YYYY-MM-DD with month 01-12 and day 01-31. So regex: r\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$\'\n\nBut note: The user says "no need to check month lengths". So the day part doesn\'t check if it\'s valid for that month. So the regex is just: four digits year, hyphen, month 01-12: (0[1-9]|1[0-2]), hyphen, day 01-31: (0[1-9]|[12]\\d|3[01]).\n\nThus: r\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$\'\n\nBut Python\'s re.fullmatch will require the entire string to match. So that\'s correct.\n\nBut the question says: "Write a single regular expression (Python re syntax, to be used with re.fullmatch) that matches dates... Reply with ONLY the regex in a code block."\n\nSo just the regex string. Should be:\n\nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$\'\n\nBut maybe it\'s better to write it without the raw string? But in Python raw strings start with r so that\'s needed.\n\nSo final answer: \nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$\''; wrong on ['2024-02-29', '1999-12-31', '2000-01-01'])

- 479 tokens in 4.9s, finish: stop

import re
pattern = r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$'
print(pattern)
```

Wait the user wants only the regex. The regex should match YYYY-MM-DD with month 01-12 and day 01-31. So regex: r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$'

But note: The user says "no need to check month lengths". So the day part doesn't check if it's valid for that month. So the regex is just: four digits year, hyphen, month 01-12: (0[1-9]|1[0-2]), hyphen, day 01-31: (0[1-9]|[12]\d|3[01]).

Thus: r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$'

But Python's re.fullmatch will require the entire string to match. So that's correct.

But the question says: "Write a single regular expression (Python re syntax, to be used with re.fullmatch) that matches dates... Reply with ONLY the regex in a code block."

So just the regex string. Should be:

r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$'

But maybe it's better to write it without the raw string? But in Python raw strings start with r so that's needed.

So final answer: 
r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$'
