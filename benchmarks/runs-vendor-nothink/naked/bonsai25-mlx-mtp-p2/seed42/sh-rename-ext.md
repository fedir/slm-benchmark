# bonsai25-mlx-mtp-p2 / sh-rename-ext / seed 42 / naked

## Prompt

The current directory contains some `.txt` files and other files. Rename every `.txt` file to the same name with the extension `.md`. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 33 tokens in 1.8s, finish: stop

```bash
for f in *.txt; do [ -f "$f" ] && mv "$f" "${f%.txt}.md"; done
```
