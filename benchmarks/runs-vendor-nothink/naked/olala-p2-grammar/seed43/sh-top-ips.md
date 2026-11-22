# olala-p2-grammar / sh-top-ips / seed 43 / naked

## Prompt

The file `access.log` has an IP address as the first space-separated field of each line. Print the 3 most frequent IP addresses with their counts, one per line as `COUNT IP`, most frequent first, ties broken by IP address in ascending string order. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 36 tokens in 0.7s, finish: stop

```bash
cut -d' ' -f1 access.log | sort | uniq -c | sort -k1,1nr | head -n3
```
