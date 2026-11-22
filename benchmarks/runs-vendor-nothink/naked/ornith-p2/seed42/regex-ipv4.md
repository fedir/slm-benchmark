# ornith-p2 / regex-ipv4 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '(?:(?:25[0-5]|2[0-4]\\d|[01]?\\d?\\d|(?<=\\.)2[0-4]\\d|(?<=\\.)25[0-5])\\.){3}(?:25[0-5]|2[0-4]\\d|[01]?\\d?\\d)')

- 82 tokens in 2.3s, finish: stop

```
(?:(?:25[0-5]|2[0-4]\d|[01]?\d?\d|(?<=\.)2[0-4]\d|(?<=\.)25[0-5])\.){3}(?:25[0-5]|2[0-4]\d|[01]?\d?\d)
```
