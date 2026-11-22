# ornith-mlx-terse / regex-ipv4 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^(?:(?:25[0-5]|2[0-4]\\d|[01]?\\d?\\d|0)\\.)+(?:25[0-5]|2[0-4]\\d|[01]?\\d?\\d|0)$'; wrong on ['!1.2.3', '!1.2.3.4.5'])

- 62 tokens in 2.0s, finish: stop

```
^(?:(?:25[0-5]|2[0-4]\d|[01]?\d?\d|0)\.)+(?:25[0-5]|2[0-4]\d|[01]?\d?\d|0)$
```
