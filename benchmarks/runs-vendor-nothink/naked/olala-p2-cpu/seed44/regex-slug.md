# olala-p2-cpu / regex-slug / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a URL slug: lowercase letters and digits in words separated by single hyphens, with no leading, trailing or doubled hyphen. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex "import re\nprint(re.compile(r'^[a-z0-9]+(?:-[a-z0-9]+)*$').match)\nBut wait, re.fullmatch expects a pattern that is anchored at start and end? Actually fullmatch uses pattern to match whole string.\n\nWe need pattern that matches string composed of lowercase letters and digits, hyphens in between words separated by single hyphens. So no leading/trailing/hyphen doubles. So pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$\n\nBut re.fullmatch would use pattern directly? Wait, re.fullmatch returns match object if pattern matches entire string. So we can use pattern without ^ and $ but fullmatch ensures matches entire string. So pattern: [a-z0-9]+(?:-[a-z0-9]+)* should match.\n\nBut does [a-z0-9]+ allow hyphens? No. So first part [a-z0-9]+ matches first word then optional ( - word ) repeated any number times.\n\nThus regex: r'^[a-z0-9]+(?:-[a-z0-9]+)*$' but fullmatch automatically requires match whole string? Yes.\n\nSo final answer: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'\n\nBut need Python syntax: re.compile(r'^[a-z0-9]+(?:-[a-z0-9]+)*$'). Actually re.fullmatch expects pattern with full match. But fullmatch expects pattern like r'^[a-z0-9]+(?:-[a-z0-9]+)*$' works because ^ and $ anchored. Without ^ and $, fullmatch also works because it requires match entire string. So simplest: r'[a-z0-9]+(?:-[a-z0-9]+)*'\n\nTest: 'hello-world' should match.\n\nThus final regex: r'^[a-z0-9]+(?:-[a-z0-9]+)*$' is explicit.\n\nBetter to include ^ and $ to ensure it's full match? But fullmatch already checks whole string, but anchored helps? Not needed. But typical pattern for regex is: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'\n\nThus output: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'\n\nNow provide code block only."; wrong on ['hello', 'hello-world', 'a1-b2-c3', '2024-report', 'x'])

- 529 tokens in 7.3s, finish: stop

import re
print(re.compile(r'^[a-z0-9]+(?:-[a-z0-9]+)*$').match)
But wait, re.fullmatch expects a pattern that is anchored at start and end? Actually fullmatch uses pattern to match whole string.

We need pattern that matches string composed of lowercase letters and digits, hyphens in between words separated by single hyphens. So no leading/trailing/hyphen doubles. So pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$

But re.fullmatch would use pattern directly? Wait, re.fullmatch returns match object if pattern matches entire string. So we can use pattern without ^ and $ but fullmatch ensures matches entire string. So pattern: [a-z0-9]+(?:-[a-z0-9]+)* should match.

But does [a-z0-9]+ allow hyphens? No. So first part [a-z0-9]+ matches first word then optional ( - word ) repeated any number times.

Thus regex: r'^[a-z0-9]+(?:-[a-z0-9]+)*$' but fullmatch automatically requires match whole string? Yes.

So final answer: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

But need Python syntax: re.compile(r'^[a-z0-9]+(?:-[a-z0-9]+)*$'). Actually re.fullmatch expects pattern with full match. But fullmatch expects pattern like r'^[a-z0-9]+(?:-[a-z0-9]+)*$' works because ^ and $ anchored. Without ^ and $, fullmatch also works because it requires match entire string. So simplest: r'[a-z0-9]+(?:-[a-z0-9]+)*'

Test: 'hello-world' should match.

Thus final regex: r'^[a-z0-9]+(?:-[a-z0-9]+)*$' is explicit.

Better to include ^ and $ to ensure it's full match? But fullmatch already checks whole string, but anchored helps? Not needed. But typical pattern for regex is: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

Thus output: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

Now provide code block only.
