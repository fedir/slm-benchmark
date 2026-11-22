# ornith-p2 / regex-uuid / seed 43 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '(?<![0-9A-Fa-f])(?:(?<=h)|(?<=-))(?:[0-9a-f]{8})(?:-(?:[0-9a-f]{4})){2}(?:-(?:[0-9a-f]{4})){3}-(?:[0-9a-f]{12})(?![0-9a-fA-F])'; wrong on ['123e4567-e89b-12d3-a456-426614174000', '00000000-0000-0000-0000-000000000000', 'ffffffff-ffff-ffff-ffff-ffffffffffff'])

- 87 tokens in 2.4s, finish: stop

```
(?<![0-9A-Fa-f])(?:(?<=h)|(?<=-))(?:[0-9a-f]{8})(?:-(?:[0-9a-f]{4})){2}(?:-(?:[0-9a-f]{4})){3}-(?:[0-9a-f]{12})(?![0-9a-fA-F])
```
