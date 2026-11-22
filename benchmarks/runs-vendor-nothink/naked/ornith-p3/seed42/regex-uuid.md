# ornith-p3 / regex-uuid / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a UUID in canonical form: 8-4-4-4-12 LOWERCASE hex digits separated by hyphens. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: invalid regex '(?<![0-9A-Fa-f])(?:(?:(?<=0)[0-9a-f]|(?<=a)[a-f]|(?<=b)[a-f]|(?<=c)[a-f]|(?<=d)[a-f]|(?<=e)[e-f]|(?<=f)[f]|[0-9a-f])-[0-9a-f]{2}){2}(?:-[0-9a-f]{3}){2}-[0-9a-f]{12})(?![0-9a-fA-F])': unbalanced parenthesis at position 164)

- 121 tokens in 3.1s, finish: stop

```
(?<![0-9A-Fa-f])(?:(?:(?<=0)[0-9a-f]|(?<=a)[a-f]|(?<=b)[a-f]|(?<=c)[a-f]|(?<=d)[a-f]|(?<=e)[e-f]|(?<=f)[f]|[0-9a-f])-[0-9a-f]{2}){2}(?:-[0-9a-f]{3}){2}-[0-9a-f]{12})(?![0-9a-fA-F])
```
