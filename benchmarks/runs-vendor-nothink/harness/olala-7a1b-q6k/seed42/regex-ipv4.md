# olala-7a1b-q6k / regex-ipv4 / seed 42 / harness

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a valid IPv4 address: four decimal numbers 0-255 separated by dots. Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: PASS (hidden: regex '^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$')

- 513 tokens in 5.4s, finish: stop
- verifier: pass

```python
r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'
```

But note the regex must be a raw string, so the triple single quotes. Actually, the code block should be just the regex, not including the triple quotes. So the regex is:

```regex
^(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$
```

That's the regular expression for an IPv4 address.

I'll just put that inside a code block with ```python. The user didn't ask for triple quotes but it's just a regex. I will use double quotes for the regex. Actually, Python's re can use raw string.

Thus:

```python
r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'
```

But the requirement: "Reply with ONLY the regex in a code block, no explanation." So just the regex in a code block, no extra text.

I'll output the code block with the regex.

```python
r'^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$'
```
