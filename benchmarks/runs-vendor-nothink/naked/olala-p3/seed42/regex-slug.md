# olala-p3 / regex-slug / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a URL slug: lowercase letters and digits in words separated by single hyphens, with no leading, trailing or doubled hyphen. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex 'import re\npattern = r\'^[a-z0-9]+(?:-[a-z0-9]+)*$\'\n\nBut I need to use fullmatch, so it should be r\'^[a-z0-9]+(?:-[a-z0-9]+)*$\'\n\nWait, but regex is for URL slug: lowercase letters and digits, hyphens, no consecutive hyphens, no leading/trailing hyphens.\n\nPattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$ matches a string that starts with a lowercase letter or number, followed by zero or more groups of hyphen and lowercase letter or number.\n\nBut the problem says "no leading, trailing or doubled hyphen". So pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$ works, because (?:-[a-z0-9]+) means hyphen then letters.\n\nBut is there better pattern? "sl" in python? Actually need single hyphen, no duplicates.\n\nSo pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$ \n\nBut to be stricter: ^[a-z0-9]+(?:-[a-z0-9]+)*$ \n\nThis matches: starts with [a-z0-9]+, then zero or more (hyphen followed by [a-z0-9]+) groups.\n\nBut need to check: for example, "a-b-c" -> yes, "a" -> yes, "a-b" -> yes, "ab" -> yes, "a" -> yes, "a-b-" -> no, "a--b" -> no.\n\nSo it\'s correct.\n\nThus answer:\n\nimport re\n\nBut they want just the regex.\n\nSo: r\'^[a-z0-9]+(?:-[a-z0-9]+)*$\'\n\nBut the question says "Python `re` syntax". So it\'s r\'^[a-z0-9]+(?:-[a-z0-9]+)*$\'\n\nHowever the request: "Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a URL slug: lowercase letters and digits in words separated by single hyphens, with no leading, trailing or doubled hyphen." So it\'s exactly that.\n\nFinal regex: r\'^[a-z0-9]+(?:-[a-z0-9]+)*$\'\n\nBut wait, "lowercase letters and digits" so letters a-z and 0-9. So [a-z0-9]. So that\'s correct.\n\nThus answer: r\'^[a-z0-9]+(?:-[a-z0-9]+)*$\'\n\nI\'ll provide it.'; wrong on ['hello', 'hello-world', 'a1-b2-c3', '2024-report', 'x'])

- 596 tokens in 6.2s, finish: stop

import re
pattern = r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

But I need to use fullmatch, so it should be r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

Wait, but regex is for URL slug: lowercase letters and digits, hyphens, no consecutive hyphens, no leading/trailing hyphens.

Pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$ matches a string that starts with a lowercase letter or number, followed by zero or more groups of hyphen and lowercase letter or number.

But the problem says "no leading, trailing or doubled hyphen". So pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$ works, because (?:-[a-z0-9]+) means hyphen then letters.

But is there better pattern? "sl" in python? Actually need single hyphen, no duplicates.

So pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$ 

But to be stricter: ^[a-z0-9]+(?:-[a-z0-9]+)*$ 

This matches: starts with [a-z0-9]+, then zero or more (hyphen followed by [a-z0-9]+) groups.

But need to check: for example, "a-b-c" -> yes, "a" -> yes, "a-b" -> yes, "ab" -> yes, "a" -> yes, "a-b-" -> no, "a--b" -> no.

So it's correct.

Thus answer:

import re

But they want just the regex.

So: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

But the question says "Python `re` syntax". So it's r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

However the request: "Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a URL slug: lowercase letters and digits in words separated by single hyphens, with no leading, trailing or doubled hyphen." So it's exactly that.

Final regex: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

But wait, "lowercase letters and digits" so letters a-z and 0-9. So [a-z0-9]. So that's correct.

Thus answer: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

I'll provide it.
