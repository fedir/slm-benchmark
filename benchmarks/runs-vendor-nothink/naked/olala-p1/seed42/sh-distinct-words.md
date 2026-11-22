# olala-p1 / sh-distinct-words / seed 42 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['12 text.txt'], expected ['9'])

- 15 tokens in 0.6s, finish: stop

wc -w text.txt | sort -u

