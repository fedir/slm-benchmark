# gemma-p2 / regex-ipv4 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^([0-9]|[1-9][0-9]{1,2}|2[0-4][0-9]|25[0-5])(\\.([0-9]|[1-9][0-9]{1,2}|2[0-4][0-9]|25[0-5]))*$'; wrong on ['!256.1.1.1', '!1.2.3', '!1.2.3.4.5', '!300.1.1.1'])

- 79 tokens in 1.9s, finish: stop

```python
r"^([0-9]|[1-9][0-9]{1,2}|2[0-4][0-9]|25[0-5])(\.([0-9]|[1-9][0-9]{1,2}|2[0-4][0-9]|25[0-5]))*$"```
