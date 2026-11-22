# olala-p2 / sh-distinct-words / seed 44 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['3 the'], expected ['9'])

- 42 tokens in 0.9s, finish: stop

cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort | uniq -c | tail -n1
```
