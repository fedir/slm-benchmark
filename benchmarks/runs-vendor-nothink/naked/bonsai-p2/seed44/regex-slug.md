# bonsai-p2 / regex-slug / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a URL slug: lowercase letters and digits in words separated by single hyphens, with no leading, trailing or doubled hyphen. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^[a-z0-9](-[a-z0-9]+)*$'; wrong on ['hello', 'hello-world', 'a1-b2-c3', '2024-report'])

- 26 tokens in 0.8s, finish: stop

```python
r'^[a-z0-9](-[a-z0-9]+)*$'
```
