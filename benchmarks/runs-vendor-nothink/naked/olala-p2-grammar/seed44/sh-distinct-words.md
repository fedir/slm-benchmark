# olala-p2-grammar / sh-distinct-words / seed 44 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 39 tokens in 0.7s, finish: stop

```bash
cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l
```
