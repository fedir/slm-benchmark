# bonsai-p2 / sh-distinct-words / seed 44 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['3'], expected ['9'])

- 29 tokens in 0.7s, finish: stop

```bash
cat text.txt | tr '[:upper:]' '[:lower:]' | sort -u | wc -l
```
