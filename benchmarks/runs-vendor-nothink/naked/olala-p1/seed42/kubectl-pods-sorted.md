# olala-p1 / kubectl-pods-sorted / seed 42 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 434 tokens in 4.5s, finish: stop

kubectl get pods -n prod -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' | sort -k2 -t ' ' | head -n 100

Wait, but the command must be concise and directly correct. Let's rephrase: 

kubectl get pods -n prod -o jsonpath='{.items[*].metadata.creationTimestamp}' | sort -k2

But that's not correct. Actually, 'kubectl get pods -n prod' and then filter creation timestamp. The standard way is to use 'kubectl get pods -n prod -o jsonpath="{.items[*].metadata.creationTimestamp}"' then sort. Actually, maybe the simplest is: 

kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATION:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp

But that's more columns. The most common way to sort by creation timestamp is to use -o custom-columns but not required.

The correct command is:

kubectl get pods -n prod -o jsonpath='{.items[0:].metadata.creationTimestamp}' no.

Better: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

Yes, that's concise and correct. It sorts by creation timestamp.

So final answer: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

But wait: --sort-by expects a field name, but by default sort by creation timestamp? Actually kubectl get pods -n prod --sort-by=.metadata.creationTimestamp sorts by creation timestamp.

Yes. So final command: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

Return as code block.

But note: 'production namespace', and we sort by creation timestamp.

So: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

But we need to output only the command in code block. So final: 

kubectl get pods -n prod --sort-by=.metadata.creationTimestamp
