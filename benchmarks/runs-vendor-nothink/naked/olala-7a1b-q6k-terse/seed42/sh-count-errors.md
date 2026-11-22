# olala-7a1b-q6k-terse / sh-count-errors / seed 42 / naked

## Prompt

The file `app.log` is in the current directory. Print the number of lines that contain the exact word ERROR (uppercase), and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['4'], expected ['3'])

- 58 tokens in 0.9s, finish: stop

grep -c "ERROR" app.log
```
