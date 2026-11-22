# olala-p2-q8safe / sh-count-errors / seed 43 / naked

## Prompt

The file `app.log` is in the current directory. Print the number of lines that contain the exact word ERROR (uppercase), and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['4'], expected ['3'])

- 15 tokens in 0.6s, finish: stop

cat app.log | grep -c 'ERROR'

