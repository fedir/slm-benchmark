# olala-p2-q8safe / sh-distinct-words / seed 42 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['18'], expected ['9'])

- 41 tokens in 0.8s, finish: stop

cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort | uniq -c | wc -w
```
