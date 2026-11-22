# olala-p2-grammar / sh-distinct-words / seed 42 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['0'], expected ['9'])

- 28 tokens in 0.6s, finish: stop

```bash
tr '[:upper:]' '[:lower:]' | sort | uniq -c | wc -l
```
