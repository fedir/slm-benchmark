# olala-p2-q8safe / sh-distinct-words / seed 43 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 498 tokens in 5.8s, finish: stop

cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l

But need to check: distinct words ignoring case: we need to sort and remove duplicates. So: sort -u will sort then remove duplicates. Actually we need distinct words ignoring case: better convert to lowercase and then use sort -u, then count.

So pipeline: cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l

But is tr -s correct for consecutive spaces? The input is words separated by spaces and newlines. So each word on its own line. After lowercasing and replacing spaces with newlines: cat -> words separated by spaces and newlines: Actually tr '[:upper:]' '[:lower:]' will convert uppercase to lowercase. Then tr -s ' ' '\n' will replace spaces with newlines? But if there are spaces between words, we need to split by whitespace. The best approach: cat text.txt | tr '[:upper:]' '[:lower:]' | tr ' ' '\n' | sort -u | wc -l

But there may be multiple spaces. So we could use tr -s '[:space:]' '\n' maybe simpler: cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l

But the tr -s ' ' '\n' will collapse multiple spaces to single newline? Yes. Then each word on a new line. So sort -u and wc -l counts distinct.

Thus the command:

cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l

That prints number of distinct words ignoring case.

But we need exactly one command. So that is one one-liner.

Thus output:

```bash
cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l
```
