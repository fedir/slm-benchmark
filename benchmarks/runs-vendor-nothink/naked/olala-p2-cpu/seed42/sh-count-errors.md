# olala-p2-cpu / sh-count-errors / seed 42 / naked

## Prompt

The file `app.log` is in the current directory. Print the number of lines that contain the exact word ERROR (uppercase), and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['4'], expected ['3'])

- 968 tokens in 12.0s, finish: stop

cat app.log | grep -c 'ERROR' 
but the question says "exact word ERROR" uppercase. However, word boundaries needed? It says exact word ERROR. So we want lines with the word ERROR. Using grep -o? But count only lines where word appears as word. The command grep -c 'ERROR' will count occurrences of the literal 'ERROR', not whole words. But requirement: exact word ERROR. So might need word boundaries: grep -o -w? Actually we need to count lines containing 'ERROR' as a whole word. Use grep -c -w? But grep -w counts whole words. But we want lines that contain the word ERROR. So use grep -c 'ERROR' but with word boundaries? Use grep -c -w 'ERROR'? However, -w is not standard? Let's think: to count lines with word 'ERROR' as a whole word, we use grep -o -w 'ERROR'? Actually 'ERROR' may appear multiple times, each occurrence counts? The count of lines where the word appears. So grep -c -w is not needed? Let's do grep -c -w 'ERROR'? But that might treat 'ERROR' not as word? Actually -w matches whole word. So we can do grep -c -w 'ERROR' app.log. But need to count lines where it appears. The -c option: number of lines containing pattern. So pattern 'ERROR' is a word? If we search for 'ERROR' with -w, it will match if it's a whole word. So 'ERROR' as a word. So command: grep -c -w 'ERROR' app.log.

But the question says "exact word ERROR uppercase". So the command should be: grep -c -w 'ERROR' app.log

But need to output number of lines containing the word. So this should work.

Thus: grep -c -w 'ERROR' app.log

But -w is not default; we rely on regex. Actually grep -w matches word boundaries. The regex to match a word: '^ERROR$'? No. So 'ERROR' with -w matches the word? Usually grep -w matches word boundaries. So 'ERROR' with -w matches a word. So command: grep -c -w 'ERROR' app.log

But -c option: count matches, then -w ensures whole word? Actually -w is for whole word matching. So yes.

Thus output: grep -c -w 'ERROR' app.log

But we want count of lines containing the word, not total matches. The -c option counts lines that contain pattern, not matches. So grep -c 'ERROR' would count occurrences? No: -c counts the number of lines that match the pattern, not number of matches. So that's correct. So grep -c 'ERROR' app.log would count lines where the exact word appears as a substring? But it's uppercase. So if we use grep -c 'ERROR', it will match lines with the word 'ERROR' anywhere. But 'ERROR' might be part of 'ERRORS' or 'ERRORS'? That would not be exact word. So need word boundaries.

Better: grep -c -w 'ERROR' app.log? But -w also uses word boundaries. I think we can do: grep -c 'ERROR' app.log will count lines with word 'ERROR' as a whole word? Actually if the line has 'ERROR' inside other words? In regex, it matches any substring? Not with word boundaries. So using -w is better. The pattern 'ERROR' with -w will match if it's a whole word, not substring. Example: app.log contains 'ERRORS', then 'ERROR' appears but not as whole word? 'ERRORS' includes 'ERROR' as prefix, not whole word. So -w works. So final command: grep -c -w 'ERROR' app.log

But -w is optional? But it's safer. Let's output this.

Thus answer: grep -c -w 'ERROR' app.log

But there is nuance: -w may not be supported? Usually grep -w works. So I think it's okay.

Thus output code block with: grep -c -w 'ERROR' app.log

But maybe easier: grep -o -w 'ERROR' app.log? But that would output each occurrence and count lines with matches? Actually grep -c counts lines containing. So -c is fine.

Thus final answer: grep -c -w 'ERROR' app.log

Now code block.
