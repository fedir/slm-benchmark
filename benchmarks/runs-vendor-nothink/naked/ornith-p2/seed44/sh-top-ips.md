# ornith-p2 / sh-top-ips / seed 44 / naked

## Prompt

The file `access.log` has an IP address as the first space-separated field of each line. Print the 3 most frequent IP addresses with their counts, one per line as `COUNT IP`, most frequent first, ties broken by IP address in ascending string order. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 45 tokens in 1.4s, finish: stop

```
awk '{c[$1]++} END{for(ip in c) print c[ip], ip}' access.log | sort -k1,1nr -k2,2 | head -3
```
