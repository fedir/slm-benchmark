# olala-p2-cpu / regex-date / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches dates in the format YYYY-MM-DD where the month is 01-12 and the day is 01-31 (no need to check month lengths). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex "import re\nprint(re.compile(r'^\\d{4}-\\d{2}-\\d{2}$').match)\nimport re\nprint(re.compile(r'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$').match) No explanation just regex. Wait but they want a single regex in code block. Should be r'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$' but need to ensure it matches fullformat. Or simpler: r'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'? Wait they require month 01-12, day 01-31. So month: [01][0-9] or [12]? Actually (0[1-9]|1[0-2]) - that's correct for month 01 to 12. Day: (0[1-9]|[12][0-9]|3[01]) - covers 01-31. So regex: r'^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'. Yes."; wrong on ['2024-02-29', '1999-12-31', '2000-01-01'])

- 378 tokens in 5.3s, finish: stop

import re
print(re.compile(r'^\d{4}-\d{2}-\d{2}$').match)
import re
print(re.compile(r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$').match) No explanation just regex. Wait but they want a single regex in code block. Should be r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$' but need to ensure it matches fullformat. Or simpler: r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'? Wait they require month 01-12, day 01-31. So month: [01][0-9] or [12]? Actually (0[1-9]|1[0-2]) - that's correct for month 01 to 12. Day: (0[1-9]|[12][0-9]|3[01]) - covers 01-31. So regex: r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$'. Yes.
