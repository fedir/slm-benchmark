# ornith-p2 / sh-rename-ext / seed 42 / naked

## Prompt

The current directory contains some `.txt` files and other files. Rename every `.txt` file to the same name with the extension `.md`. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['a.txt', 'b.txt', 'c.txt', 'notes.bak'], expected ['a.md', 'b.md', 'c.md', 'notes.bak'])

- 49 tokens in 1.4s, finish: stop

```
for f in *.txt; do [ -e "${f%.txt}.md" ] && mv "$f" "${f%.txt}.md" || echo "Skipping existing: ${f%.txt}.md"; done
```
