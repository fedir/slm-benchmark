# olala-p3 / sh-rename-ext / seed 42 / naked

## Prompt

The current directory contains some `.txt` files and other files. Rename every `.txt` file to the same name with the extension `.md`. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['a.txt', 'b.txt', 'c.txt', 'notes.bak'], expected ['a.md', 'b.md', 'c.md', 'notes.bak'])

- 767 tokens in 7.8s, finish: stop

find . -name "*.txt" -exec rename 's/.txt/.md/' {} \;
But rename is not part of core utilities. Use sed instead. So: find . -name "*.txt" -exec sed -i 's/.txt/.md/' {} \;

But sed -i doesn't work on all files. Better use mv with a regex replacement. find . -name "*.txt" -exec bash -c 'mv "$0" "${0%.txt}.md"' {} \;

But this creates .md from .txt. However, rename would be better. In GNU coreutils, rename is present. But it's not in the standard. So use mv: find . -name "*.txt" -exec mv -i "{}" "{}.md" \; Not sure. The safest: find . -name "*.txt" -exec bash -c 'mv "$0" "$(basename "$0" .txt).md"' {} \; Actually mv cannot use pattern substitution. I need to use sed. In bash: find . -name "*.txt" -exec sed -i 's/\.txt\.md/' {} \; No sed -i changes the filename. I think a better approach: find . -name "*.txt" -exec sh -c 'for f; do mv "$f" "${f%.txt}.md"; done' _ {} \; But one-liner: find . -name "*.txt" -exec sh -c 'mv -v "$0" "${0%.txt}.md"' {} \; Not correct. Actually: find . -name "*.txt" -exec bash -c 'mv "$1" "${1%.txt}.md"' {} \; This renames *.txt to *.md. So the command: find . -name "*.txt" -exec bash -c 'mv "$1" "${1%.txt}.md"' {} \; But we want only rename without echo. So: find . -name "*.txt" -exec bash -c 'mv "$1" "${1%.txt}.md"' {} \; I'll put this as the answer. So: find . -name "*.txt" -exec bash -c 'mv "$1" "${1%.txt}.md"' {} \; But need to avoid duplicate. Actually, let's use find and rename: find . -name "*.txt" -exec rename 's/.txt/.md/' {} \; But rename is not standard. Let's use the simplest: find . -name "*.txt" -exec mv -i "{}" "{}.md" \; But this creates .md from .txt. This should work. So: find . -name "*.txt" -exec mv -i "{}" "{}.md" \; This renames. So the answer is: find . -name "*.txt" -exec mv -i "{}" "{}.md" \;

But the -exec mv -i {} {} is not correct. Actually, we can do: find . -name "*.txt" -exec bash -c 'mv "$1" "${1%.txt}.md"' {} \; So the command: find . -name "*.txt" -exec bash -c 'mv "$1" "${1%.txt}.md"' {} \; That will rename. I'll provide that. But we need a code block, so: 

find . -name "*.txt" -exec bash -c 'mv "$1" "${1%.txt}.md"' {} \;

But this creates a new name, so yes. So final answer.
