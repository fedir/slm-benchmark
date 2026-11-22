# ornith-mlx-terse / sh-distinct-words / seed 42 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 47 tokens in 1.4s, finish: stop

```bash
tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' \t\n' '\n' | sed '/^$/d' | sort -u | wc -l
```
