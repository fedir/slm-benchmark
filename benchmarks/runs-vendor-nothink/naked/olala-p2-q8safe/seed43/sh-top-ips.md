# olala-p2-q8safe / sh-top-ips / seed 43 / naked

## Prompt

The file `access.log` has an IP address as the first space-separated field of each line. Print the 3 most frequent IP addresses with their counts, one per line as `COUNT IP`, most frequent first, ties broken by IP address in ascending string order. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['1 10.0.0.9', '2 10.0.0.1', '2 10.0.0.3', '3 10.0.0.2'], expected ['3 10.0.0.2', '2 10.0.0.1', '2 10.0.0.3'])

- 41 tokens in 0.8s, finish: stop

cat access.log | cut -d' ' -f1 | sort | uniq -c | sort -k1,1nr | sort -k2,2n
```
