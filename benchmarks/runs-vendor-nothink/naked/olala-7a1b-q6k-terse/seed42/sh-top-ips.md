# olala-7a1b-q6k-terse / sh-top-ips / seed 42 / naked

## Prompt

The file `access.log` has an IP address as the first space-separated field of each line. Print the 3 most frequent IP addresses with their counts, one per line as `COUNT IP`, most frequent first, ties broken by IP address in ascending string order. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['10.0.0.9 1', '10.0.0.1 2', '10.0.0.3 2'], expected ['3 10.0.0.2', '2 10.0.0.1', '2 10.0.0.3'])

- 58 tokens in 0.9s, finish: stop

cat access.log | awk -F' ' '{print $1}' | sort | uniq -c | sort -k2,2n | sort -k1,1 | awk '{print $2" "$1}' | head -n 3
```
