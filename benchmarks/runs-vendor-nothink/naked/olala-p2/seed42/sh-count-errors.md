# olala-p2 / sh-count-errors / seed 42 / naked

## Prompt

The file `app.log` is in the current directory. Print the number of lines that contain the exact word ERROR (uppercase), and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['4'], expected ['3'])

- 493 tokens in 5.1s, finish: stop

cat app.log | grep -c 'ERROR'

Wait need to ensure exact word. Use grep -o? But count occurrences of word ERROR. Use grep -oE '\bERROR\b' app.log | wc -l? But command length? Use grep -c -E '\bERROR\b'? But -c counts lines containing pattern. Actually grep -c 'ERROR' returns lines containing 'ERROR'. But we need exact word not just any occurrence. Use grep -oE '\bERROR\b' | wc -l? That would count each occurrence of word. The requirement: number of lines that contain the exact word ERROR (uppercase). So each line containing the word once. Use grep -Eo 'ERROR' app.log | wc -l? But that counts all occurrences of word per line. But need per line count if it contains at least one? 'lines that contain the exact word ERROR (uppercase)' i.e. if line contains at least one occurrence? But "the exact word ERROR (uppercase)" means the word error appears exactly as word. Could be multiple? Usually they want lines with at least one occurrence. But grep -c 'ERROR' returns number of lines that have at least one. Actually grep -c matches lines containing the pattern. So using grep -c 'ERROR' will count lines with at least one occurrence. That's likely correct.

But to be precise: grep -o 'ERROR' app.log counts occurrences. For each line, if it contains at least one, then grep -c 'ERROR' returns number of lines. So answer is cat app.log | grep -c 'ERROR'.

But need to match uppercase only? Pattern 'ERROR' is uppercase, so grep matches uppercase. Yes.

So one-liner: cat app.log | grep -c 'ERROR'

But grep -c expects regex? It's literal string? Actually -c counts matching lines, so it matches literal string. Yes.

Thus output: number of lines containing 'ERROR'.

Thus code: cat app.log | grep -c 'ERROR'

Wrap in code block:

```
cat app.log | grep -c 'ERROR'
```

But is that correct? For example line: "something ERROR something else" will be counted. Yes.

Thus answer: one-liner.

So final code block with that command.
