# olala-p2-grammar / sh-rename-ext / seed 42 / naked

## Prompt

The current directory contains some `.txt` files and other files. Rename every `.txt` file to the same name with the extension `.md`. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['a.txt', 'b.txt', 'c.txt', 'notes.bak'], expected ['a.md', 'b.md', 'c.md', 'notes.bak'])

- 37 tokens in 0.7s, finish: stop

```bash
find . -name '*.txt' -exec rename 's\.txt\.md\.txt\.md' '%s\.txt\.md' {} +```
