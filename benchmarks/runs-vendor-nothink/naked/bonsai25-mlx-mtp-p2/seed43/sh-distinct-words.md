# bonsai25-mlx-mtp-p2 / sh-distinct-words / seed 43 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 42 tokens in 2.2s, finish: stop

```bash
tr -d '\n' < text.txt | tr 'A-Z' 'a-z' | tr -s ' ' '\n' | sort -u | wc -l
```
