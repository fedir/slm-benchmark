# ornith-mlx-terse / sh-count-errors / seed 42 / naked

## Prompt

The file `app.log` is in the current directory. Print the number of lines that contain the exact word ERROR (uppercase), and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['0'], expected ['3'])

- 16 tokens in 0.7s, finish: stop

```bash
grep -c -x 'ERROR' app.log
```
