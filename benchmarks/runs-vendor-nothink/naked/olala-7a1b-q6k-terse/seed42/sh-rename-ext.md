# olala-7a1b-q6k-terse / sh-rename-ext / seed 42 / naked

## Prompt

The current directory contains some `.txt` files and other files. Rename every `.txt` file to the same name with the extension `.md`. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['a.txt', 'b.txt', 'c.txt', 'notes.bak'], expected ['a.md', 'b.md', 'c.md', 'notes.bak'])

- 277 tokens in 3.0s, finish: stop

```bash
find . -name "*.txt" -exec rename 's/\.txt$/.md/' {} \;
```

But wait, that's not a valid bash command. We need to use the rename command or use 'mv' and a loop. However, we cannot use 'rename' command. Let's correct.

We can use 'for' loop. Let's use 'mv' command. But rename is more reliable.

Actually, we can use 'find . -name "*.txt" -exec mv "$0" "${0%.txt}.md" \;'. This renames each .txt file to .md.

But the question: "Rename every `.txt` file to the same name with the extension `.md`". So we need to find all *.txt and rename them to *.md.

The command is:

```bash
for file in *.txt; do mv "$file" "${file%.txt}.md"; done
```

But the first approach is more robust across paths.

So final answer is:

```bash
for file in *.txt; do mv "$file" "${file%.txt}.md"; done
```

Let's output it in code block.
