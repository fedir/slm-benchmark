# olala-p2 / regex-date / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches dates in the format YYYY-MM-DD where the month is 01-12 and the day is 01-31 (no need to check month lengths). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex 'import re\nprint(re.compile(r\'^\\d{4}-\\d{2}-\\d{2}$\'))\n# but user wants fullmatch to be used, so regex alone should match full date? They want regex that matches the format YYYY-MM-DD with month 1-12 and day 1-31. But regex can\'t check validity of days per month, just format. The user said "no need to check month lengths". So they want just format.\n\nThe regex for YYYY-MM-DD is \\d{4}-\\d{2}-\\d{2} but also month must be 01-12 and day 01-31? Actually if they ask to match dates in format YYYY-MM-DD where month is 01-12 and day 01-31. So they require month 1-12 and day 1-31 (and format is YYYY-MM-DD). The regex would be:\n\nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$\' \n\nBut they said no need to check month lengths, but month range must be 01-12 and day 01-31. So month can be 01-12. So month 0[1-9] or 1[0-2] works. Day must be 0[1-9]|[12][0-9]|3[01]. So:\n\nr\'^\\d{4}-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12][0-9]|3[01])$\'\n\nBut fullmatch means the entire string must match. So using re.fullmatch? Actually re.fullmatch expects pattern and string, but if we use pattern alone it\'s same as fullmatch when pattern contains ^ and $.\n\nSo regex: r\'^\\d{4}-\\d{2}-\\d{2}$\' is only format, but they require month 1-12 and day 1-31. So the pattern is:\n\nr\'^\\d{4}-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12][0-9]|3[01])$\'\n\nBut they asked for re fullmatch and want to match date in this format, but month 01-12 and day 01-31. So month can be 01-12. Day 01-31.\n\nThus:\n\nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$\'\n\nBut this is longer. But I think they want just the regex for format YYYY-MM-DD with month in 1-12 and day 1-31. That is:\n\nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$\'\n\nAlternatively, more compact:\n\nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$\'\n\nBut this regex matches days correctly? For example: 2020-02-29 is valid? Actually February 29 only in leap years. But not checked. They said no need to check month lengths. So they accept any day 01-31.\n\nBut does regex allow 31-02? 02-31? Day 31 for Feb not allowed? Actually day must be 01-31 for any month? No: they said "day is 01-31" meaning any day from 1 to 31. So day 31 is okay for all months? Actually months like April have 30 days, but regex doesn\'t enforce. They said no need to check month lengths. So just check month number 01-12 and day 01-31. So any day up to 31. So yes.\n\nSo final regex: \n\nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$\'\n\nNow output code block only containing regex string.\n\nThus:\n\nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$\'\n\nWe can shorten? Use ^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$ but 3[01] is fine.\n\nSo final: \n\nr\'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$\'\n\nI\'ll use this.'; wrong on ['2024-02-29', '1999-12-31', '2000-01-01'])

- 1165 tokens in 11.8s, finish: stop

import re
print(re.compile(r'^\d{4}-\d{2}-\d{2}$'))
# but user wants fullmatch to be used, so regex alone should match full date? They want regex that matches the format YYYY-MM-DD with month 1-12 and day 1-31. But regex can't check validity of days per month, just format. The user said "no need to check month lengths". So they want just format.

The regex for YYYY-MM-DD is \d{4}-\d{2}-\d{2} but also month must be 01-12 and day 01-31? Actually if they ask to match dates in format YYYY-MM-DD where month is 01-12 and day 01-31. So they require month 1-12 and day 1-31 (and format is YYYY-MM-DD). The regex would be:

r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$' 

But they said no need to check month lengths, but month range must be 01-12 and day 01-31. So month can be 01-12. So month 0[1-9] or 1[0-2] works. Day must be 0[1-9]|[12][0-9]|3[01]. So:

r'^\d{4}-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12][0-9]|3[01])$'

But fullmatch means the entire string must match. So using re.fullmatch? Actually re.fullmatch expects pattern and string, but if we use pattern alone it's same as fullmatch when pattern contains ^ and $.

So regex: r'^\d{4}-\d{2}-\d{2}$' is only format, but they require month 1-12 and day 1-31. So the pattern is:

r'^\d{4}-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12][0-9]|3[01])$'

But they asked for re fullmatch and want to match date in this format, but month 01-12 and day 01-31. So month can be 01-12. Day 01-31.

Thus:

r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'

But this is longer. But I think they want just the regex for format YYYY-MM-DD with month in 1-12 and day 1-31. That is:

r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'

Alternatively, more compact:

r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'

But this regex matches days correctly? For example: 2020-02-29 is valid? Actually February 29 only in leap years. But not checked. They said no need to check month lengths. So they accept any day 01-31.

But does regex allow 31-02? 02-31? Day 31 for Feb not allowed? Actually day must be 01-31 for any month? No: they said "day is 01-31" meaning any day from 1 to 31. So day 31 is okay for all months? Actually months like April have 30 days, but regex doesn't enforce. They said no need to check month lengths. So just check month number 01-12 and day 01-31. So any day up to 31. So yes.

So final regex: 

r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'

Now output code block only containing regex string.

Thus:

r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'

We can shorten? Use ^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$ but 3[01] is fine.

So final: 

r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'

I'll use this.
