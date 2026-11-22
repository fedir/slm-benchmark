# olala-p2-cpu / regex-ipv4 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^((25[0-5]|2[0-4]\\d|1\\d{2}|[1-9]?\\d)\\.){3}(25[0-5]|2[0-4]\\d|1\\d{2}|[1-9]?\\d)$')

- 1894 tokens in 24.2s, finish: stop

import re
pattern = r'^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$'
print(pattern)
pattern = re.compile(r'^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$')
print(re.fullmatch(pattern, '192.168.0.1') is not None)
print(re.fullmatch(pattern, '255.255.255.255') is not None)
print(re.fullmatch(pattern, '01.0.0.1') is not None) # invalid leading zero
print(re.fullmatch(pattern, '256.0.0.1') is not None) # invalid octet
But the user wants the regex only. So I need to give regex pattern. I'll output the regex:

r'^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$'

But note: [1-9]?\d matches 0-9 after? Actually [1-9]?\d covers digits 0-9 but also can be leading zeros? Actually [1-9]?\d matches one digit from 1-9 or no digit then digits? But it's ambiguous: [1-9]?\d means optional first digit 1-9 (or none) then a digit. So if the first group has e.g. 0-999, it's okay but leading zeros are not allowed: e.g. 01.0.0.0 is invalid because of leading zero. The regex should not allow leading zeros like '01'? It should be [1-9]?\d which does allow '0'? Actually [1-9]?\d means optional [1-9] then one digit 0-9. So it could be just '0' but also '01'? No, because if the first group is '0', it's allowed but it's a single digit 0. For something like '01', that's not a valid integer. The regex should reject leading zeros for numbers > 0. But [1-9]?\d includes 0? Actually if you have [1-9]?\d, then the first optional part [1-9] is 1-9, but if omitted (like nothing) then \d is 0-9. So [1-9]?\d matches 0-9 but not 00? Actually 0 is allowed. So '01' would be matched as \d but the [1-9]?\d means optional prefix 1-9, then \d means digit. So if we have '01', the first digit is 0? Actually the pattern is: first part: digits. For e.g. '1' is ok, '10' is ok. But '01' is matched as [1-9]? No, because [1-9] matches only if it exists and is not 0. So if we have '01', the first part would be [1-9] is not present (since it starts with 0) and then \d matches '1'? Actually the pattern [1-9]?\d: if the first part is '0', then [1-9]? part is not there, then \d matches the next digit '1'. So '01' would be matched as \d after [1-9]? But the pattern [1-9]?\d matches numbers like '12', '0', '1', '9'? Actually '01' is a string of two digits: '0' and '1'. How does regex match? The regex engine sees the whole string, tries to match group: (25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\. etc. So for '01', it would be part of the octet: It would try to match [1-9]?\d: The first [1-9]? is zero or one occurrence. In '01', there is no [1-9] then a digit: the first part is '0' and then '1'? Actually the regex for the octet: (25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d). So for '01', it checks: is it a number 0-99? The condition for [1-9]?\d: If it's 0 then it matches because [1-9]? is empty then \d matches '0'. But '01' is two digits, the first digit is 0, then \d? Then the first part matches \d (digit 0), then the next digit is matched as another \d, but it's inside the group? Actually [1-9]?\d matches a string that is either: an optional [1-9] (1-9) followed by a single digit 0-9. So it cannot match two digits. Therefore '01' would be invalid because it is more than one digit and fails to match the pattern: It would fail the first condition for [1-9]?\d, because you can't have two digits. So '01' is not matched.

Thus the regex should handle leading zeros by allowing 0 only? Actually it's allowed to have '0' but not '00' etc. So '0' is allowed (valid), '00' is not because it's two digits, not allowed. So the regex pattern should reject leading zeros beyond one zero. The pattern uses [1-9]?\d which for '0' works ( [1-9]? optional, then \d = 0). For '01', [1-9]? is absent, then \d matches the next digit? Actually '01' is two digits: '0' and '1'. The [1-9]? part is empty (no 1-9 prefix), then \d matches the first digit? No, the \d matches exactly one digit. So the pattern [1-9]?\d matches exactly a string that ends with a digit that is 0-9. For '01', the first digit is '0', then the next is '1'? That would be two digits. The regex [1-9]?\d expects exactly one digit after optional prefix (which may be omitted). So '01' fails because it is two digits. Therefore it's correct.

Thus the regex pattern: r'^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$'

But [1-9]?\d also matches '0'? Yes because [1-9]? optional, then \d matches 0. So it's good.

So final regex: r'^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$'

Now output only that regex in code block.

Note: The regex must be for re.fullmatch, so the pattern must match entire string. That's what I have.

Thus answer: 

```
r'^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$'
```

But need to ensure exact matching for each octet. That's correct.

Now answer only the code block.
