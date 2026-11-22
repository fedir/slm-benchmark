# olala-p2 / regex-slug / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a URL slug: lowercase letters and digits in words separated by single hyphens, with no leading, trailing or doubled hyphen. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^[a-z0-9]+(?:-[a-z0-9]+)*$')

- 796 tokens in 8.3s, finish: stop

import re
pattern = re.compile(r'^[a-z0-9]+(?:-[a-z0-9]+)*$') but that doesn't restrict hyphens to single. I need something else.

The requirement: URL slug: lowercase letters and digits in words separated by single hyphens, no leading, trailing, or doubled hyphen. So the pattern should be: start with [a-z0-9], then optionally [a-z0-9]+ followed by a hyphen and [a-z0-9]+, repeated, but no hyphens at ends or between.

Better: start with a letter or digit, then zero or more groups of (single hyphen and more letters/digits). So something like: ^[a-z0-9]+(?:-[a-z0-9]+)*$ but that also allows double hyphens? No, because it's [a-z0-9]+, then hyphen, then [a-z0-9]+ and repeats. That would allow hyphen between any two words but no consecutive hyphens. That's okay.

However also ensure no leading/trailing hyphen. That's covered: ^ and $ start and end with something. So yes: ^[a-z0-9]+(?:-[a-z0-9]+)*$? But note: It requires at least one letter or digit, then optionally hyphen+letters/digits. That matches words separated by single hyphens. That seems correct. However does it match single hyphen? The optional part includes hyphen if present. So if no hyphens, the pattern is just the first part. So overall it's [a-z0-9]+ (one or more letters/digits) then optionally a hyphen and more [a-z0-9]+. But that does not forbid hyphens at the end? No because the final part is optional hyphen+ [a-z0-9]+. So final part always starts with hyphen only if preceded by [a-z0-9]+. So that's fine. But we need to ensure hyphens are not at start or end. The pattern starts with [a-z0-9]+ so no leading hyphen. Ends with optional hyphen+ letters/digits, so no trailing hyphen. So it's good.

But does it allow double hyphens? No, because after hyphen we have at least one more letter/digit (the [a-z0-9]+ requires at least one). So only single hyphen.

So final regex: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

But note: the regex should be a Python raw string: r'^[a-z0-9]+(?:-[a-z0-9]+)*$'

Thus answer: 

`r'^[a-z0-9]+(?:-[a-z0-9]+)*$'`

But the problem says regex for re.fullmatch. So we just give the regex pattern: `^[a-z0-9]+(?:-[a-z0-9]+)*$`

But that is the same.

So final output:

```regex
^[a-z0-9]+(?:-[a-z0-9]+)*$
```

But the user wants Python re syntax, so use double quotes? Actually Python raw string, but they ask "Python `re` syntax". Typically re.compile uses raw strings.

So in code block: 

`^[a-z0-9]+(?:-[a-z0-9]+)*$` 

No need to add any other.

Thus:

```regex
^[a-z0-9]+(?:-[a-z0-9]+)*$
```
