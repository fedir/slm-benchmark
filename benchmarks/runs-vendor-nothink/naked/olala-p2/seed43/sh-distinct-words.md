# olala-p2 / sh-distinct-words / seed 43 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 1072 tokens in 11.0s, finish: stop

cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l > answer.txt
but that's not a single line. need exactly one line.

Let's think: distinct words ignoring case, separated by spaces and newlines. How to count unique words in file text.txt, case-insensitive.

Approach: read lines, make lower case, remove empty lines? But file contains words separated by spaces and newlines. So each line may have multiple words separated by spaces. We need to split words across lines? Probably words are tokens separated by any whitespace (space or newline). So we can split on whitespace. Then ignore case.

Command: 
cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l

But this might not work. Let's test. If we have words like "Hello world", after lowercasing "hello world", then tr -s ' ' '\n' splits on any whitespace? Actually tr -s ' ' '\n' replaces spaces with newlines? Not correct. Better: split words: we can use grep -o? Not sure.

Simpler: 
tr '[:upper:]' '[:lower:]' < text.txt | sort -u | wc -l

But that counts unique words ignoring case but preserving case? No, it lowercases everything. But if words are same but different case: "Hello", "hello" become "hello". So unique words count after lowercasing and sorting unique. So:

cat text.txt | tr '[:upper:]' '[:lower:]' | sort -u | wc -l

But note: this counts distinct words after lowercasing, but may have duplicates due to punctuation? Not sure.

The instruction: the file contains words separated by spaces and newlines. So each word is separated by whitespace. So after tr '[:upper:]' '[:lower:]' we have lowercased words separated by spaces. Then sort -u removes duplicates. Then wc -l prints number of lines, each line a distinct word.

So command:

cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l

But tr -s ' ' '\n' will turn sequences of spaces into newlines? Actually tr -s will replace multiple spaces with single, but we only have single spaces.

Better: use tr ' ' '\n' to split? Not needed if we have words separated by spaces. But after lowercasing, we have words on separate lines? Actually text.txt may have multiple spaces between words. But we just want to read words as sequence. Use tr '[:upper:]' '[:lower:]' to lower case, then tr ' ' '\n' to split into words. So:

cat text.txt | tr '[:upper:]' '[:lower:]' | tr ' ' '\n' | sort -u | wc -l

Alternatively, to count distinct words, we can:

awk '{for(i=1;i<=NF;i++) {word=tolower($i); gsub(/ /,"",word); print word}}' text.txt | sort -u | wc -l

But awk is more complex.

Simplest: cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l

Yes: lowercases, lowercases spaces, splits on whitespace (spaces), sorts unique and counts lines.

Let's write:

cat text.txt | tr '[:upper:]' '[:lower:]' | tr ' ' '\n' | sort -u | wc -l

Check: after lowercasing, "Hello World" becomes "hello world". Then tr ' ' '\n' splits into "hello" and "world". Then sort -u gives unique, then wc -l prints the number of lines (unique words). So works.

But note: if there are multiple spaces, tr ' ' '\n' might split incorrectly? But words separated by spaces so we have single spaces? Probably yes.

So the command:

cat text.txt | tr '[:upper:]' '[:lower:]' | tr ' ' '\n' | sort -u | wc -l

But the problem says "nothing else". So output the number? Yes: number of distinct words.

Thus code block:

```bash
cat text.txt | tr '[:upper:]' '[:lower:]' | tr ' ' '\n' | sort -u | wc -l
```

Check: This will print a number. Yes.

But maybe it's case-insensitive but words like "hello" and "hello."? The file says words separated by spaces and newlines. So punctuation not in words? Probably not.

So command stands.

Thus final answer: one command.
