# ornith-p2 / sh-distinct-words / seed 44 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 46 tokens in 1.4s, finish: stop

```
tr '[:upper:]' '[:lower:]' < text.txt | tr -s '[:space:]' '\n' | grep -v '^$' | sort -u | wc -l
```
