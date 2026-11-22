# olala-p3 / regex-date / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches dates in the format YYYY-MM-DD where the month is 01-12 and the day is 01-31 (no need to check month lengths). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: invalid regex "import re\npattern = r'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$'\nprint(pattern)\nWait, but no print, just the pattern? The instruction says regex, not print. So pattern is the regex. Let me write just the regex: r'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$'\n\nBut wait: the regex should match YYYY-MM-DD with month 01-12 and day 01-31, no need to check validity. So:\n\nThe pattern: ^(\\d{4})-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$ — but day validation includes 01-31. The day part could be 0[1-9] for 01-09, [12][0-9] for 10-19 and 20, 30-31? Wait no: [12][0-9] is 10-19 and 20? Actually 12[0-9] would be 120-129? Wait, no. The day should be 01-31. So the day can be 0[1-9] (01-09), [12]\\d (10-19,20,30,40? Actually day up to 31. [12][0-9] would be 10-19, 20? Wait, it's [12]\\d: first digit 1 or 2, second digit 0-9 => days 10-19, 20,30-29? Wait no, no: for 3 digits: [12]\\d would be like 100-199? No, the day is two digits: first digit 1 or 2, second 0-9, which gives days 10-29, but days should be 01-31. So the day part should be: (0[1-9]|1[0-2]) for month? Wait no, day is separate. The day part should be (0[1-9]|[12][0-9]|3[01]). That would give 01-09, 10-19, 20-31. That covers all valid days. So the regex: ^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$\n\nBut also the year is 4 digits, any number. So final regex: r'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'\n\nI think that's correct.": missing ), unterminated subpattern at position 696 (line 8, column 324))

- 732 tokens in 7.5s, finish: stop

import re
pattern = r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$'
print(pattern)
Wait, but no print, just the pattern? The instruction says regex, not print. So pattern is the regex. Let me write just the regex: r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$'

But wait: the regex should match YYYY-MM-DD with month 01-12 and day 01-31, no need to check validity. So:

The pattern: ^(\d{4})-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$ — but day validation includes 01-31. The day part could be 0[1-9] for 01-09, [12][0-9] for 10-19 and 20, 30-31? Wait no: [12][0-9] is 10-19 and 20? Actually 12[0-9] would be 120-129? Wait, no. The day should be 01-31. So the day can be 0[1-9] (01-09), [12]\d (10-19,20,30,40? Actually day up to 31. [12][0-9] would be 10-19, 20? Wait, it's [12]\d: first digit 1 or 2, second digit 0-9 => days 10-19, 20,30-29? Wait no, no: for 3 digits: [12]\d would be like 100-199? No, the day is two digits: first digit 1 or 2, second 0-9, which gives days 10-29, but days should be 01-31. So the day part should be: (0[1-9]|1[0-2]) for month? Wait no, day is separate. The day part should be (0[1-9]|[12][0-9]|3[01]). That would give 01-09, 10-19, 20-31. That covers all valid days. So the regex: ^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$

But also the year is 4 digits, any number. So final regex: r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'

I think that's correct.
