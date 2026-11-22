# gemma-mlx-terse / sh-rename-ext / seed 42 / naked

## Prompt

The current directory contains some `.txt` files and other files. Rename every `.txt` file to the same name with the extension `.md`. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 240 tokens in 5.3s, finish: stop

```bash
for file in *.txt; do mv "$file" "${file%.txt}.md"; done
```
