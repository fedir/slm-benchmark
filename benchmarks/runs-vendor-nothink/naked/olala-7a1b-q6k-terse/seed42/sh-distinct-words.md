# olala-7a1b-q6k-terse / sh-distinct-words / seed 42 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output [], expected ['9'])

- 38 tokens in 0.7s, finish: stop

grep -o . text.txt | sort | uniq | wc -l > /dev/null
</keystrokes>
      <div></div>
</message>
