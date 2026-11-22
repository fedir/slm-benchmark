# olala-p2-cpu / sh-distinct-words / seed 43 / naked

## Prompt

The file `text.txt` contains words separated by spaces and newlines. Print the number of distinct words, ignoring case, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: FAIL (hidden: output ['0', '9', '0 total'], expected ['9'])

- 1342 tokens in 17.1s, finish: stop

cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l > result.txt; echo $?
cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l

Wait but I need a one-liner output of the count? Actually the requirement: Print the number of distinct words. So we need to read the file, process, output count.

Better: grep -oE '\b\w+\b' text.txt | sort | uniq | tr '[:upper:]' '[:lower:]' | sort | uniq | wc -l but simpler: using awk.

One-liner: awk 'BEGIN{n=0} {for(i=1;i<=length($0);i++) c=$0[i]; c=tolower(c); n[c]=1; } END{print length(n)}' text.txt

But awk doesn't ignore case in words? Actually need to treat words case-insensitively. Use tr to lower case all: tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort | uniq | wc -l

So command: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort | uniq | wc -l

But we need to read text.txt. So: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort | uniq | wc -l

Output is number? Actually wc -l will print count? No wc -l prints total lines. For distinct words, sort and uniq remove duplicates.

Better: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort | uniq | wc -l

That will give number of distinct words in lowercase? Yes.

So the bash command to print the number is:

tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort -u | wc -l

But wc -l counts total lines in the stream, which are one per word if sorted? Actually uniq -u on n words will count unique. Then wc -l counts all lines, which is the count of distinct? No, we need to count distinct after sorting and uniq.

But if we do uniq -c then the count is number of distinct? Actually sort -u then wc -l.

Simpler: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort | uniq | wc -l.

But wc -l will count all lines, not number of distinct. Let's test: If we have words: "apple apple", after lowercasing and replacing spaces: "apple apple" then sort and uniq gives one line, wc -l prints 1. So that's correct.

Thus command: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort | uniq | wc -l

But to just print count: we need no wc -l output? Actually we want print the number. So pipe into wc -l? Actually uniq prints one line per distinct word, then wc -l counts them.

Better: sort | uniq -d | wc -l? No.

Simpler: awk 'NR>0 {c[tolower($0)]++} END {for (w in c) if (c[w] >0) print w}' text.txt but awk not needed.

Simplest: cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort | uniq | wc -l? Wait sort and uniq produce unique sorted? Actually sort does nothing if already sorted. But uniq is needed.

Alternative: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | awk '{words[$0]++} END{for (w in words) if (words[w]>0) count++} END{print count}'

But that's longer.

Simpler: awk '{for (i=1;i<=length($0);i++) c=$0[i]; c=tolower(c); n[c]++} END{for (w in n) if (n[w]>0) print w}' but awk does not ignore duplicates.

Better: using sort and uniq: sort -u and wc -l.

The correct command: sort -u text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | uniq? Not.

Let's go with: cat text.txt | tr '[:upper:]' '[:lower:]' | tr -s ' ' '\n' | sort -u | wc -l? No, sort -u doesn't do anything to unique. The sort -u is not correct.

Better: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort -u | wc -l

But sort -u on lowercase words, sort duplicates? Actually sort -u sorts and removes duplicates automatically. So after sort -u, wc -l prints the number of lines (i.e., distinct words). So: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort -u | wc -l

But sort -u sorts the words and removes duplicates. Then wc -l prints the number of distinct words.

So final one-liner: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort -u | wc -l

But need to print output only. So command prints number of distinct words.

Thus command: tr '[:upper:]' '[:lower:]' < text.txt | tr -s ' ' '\n' | sort -u | wc -l

But this prints count, yes.

Now code block only. No explanation.

I'll output that command.
