# olala-p2-grammar / sh-top-ips / seed 42 / naked

## Prompt

The file `access.log` has an IP address as the first space-separated field of each line. Print the 3 most frequent IP addresses with their counts, one per line as `COUNT IP`, most frequent first, ties broken by IP address in ascending string order. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['10.0.0.9 1', '10.0.0.1 2', '10.0.0.3 2', '10.0.0.2 3'], expected ['3 10.0.0.2', '2 10.0.0.1', '2 10.0.0.3'])

- 42 tokens in 0.8s, finish: stop

```bash
cut -d' ' -f1 access.log | sort | uniq -c | sort -nr | sort -k1,1 | awk '{print $2,$1}'
```
