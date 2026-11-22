# olala-p2-q8safe / regex-ipv4 / seed 42 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex "pattern = r'^((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9]|0)\\.){2}(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9]|0)$'"; wrong on ['192.168.1.1', '0.0.0.0', '255.255.255.255', '10.0.42.7'])

- 180 tokens in 2.4s, finish: stop

import re
pattern = r'^((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9]|0)\.){2}(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9]|0)$'
```python
pattern = r'^((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9]|0)\.){2}(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9]|0)$'
```
