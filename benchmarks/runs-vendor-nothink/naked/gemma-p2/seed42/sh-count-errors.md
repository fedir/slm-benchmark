# gemma-p2 / sh-count-errors / seed 42 / naked

## Prompt

The file `app.log` is in the current directory. Print the number of lines that contain the exact word ERROR (uppercase), and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['0'], expected ['3'])

- 17 tokens in 0.4s, finish: stop

```bash
grep "^ERROR$" app.log | wc -l
```
