# olala-p2 / kubectl-pods-sorted / seed 42 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 758 tokens in 7.6s, finish: stop

kubectl get pods -n prod -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' | sort -k2 | awk '{print $1}'
Wait, no, that's not kubectl command to list pods sorted by creation timestamp. The standard is: kubectl get pods -n prod -o json | jq '.items[] | {name: .metadata.name, created: .metadata.creationTimestamp}' | sort -k2

But the question asks for kubectl command, not other tools. So use kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATION:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp | awk '{print $1}' 

But the simplest is: kubectl get pods -n prod -o wide --sort-by=.metadata.creationTimestamp

Actually, kubectl get pods -n prod will list pods in the prod namespace. To sort by creation timestamp: --sort-by=.metadata.creationTimestamp.

So the command: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp -o custom-columns=NAME:.metadata.name,CREATION:.metadata.creationTimestamp

But no, just list names sorted by creation timestamp: kubectl get pods -n prod -o jsonpath='{.items[*].metadata.name}' | sort -k2

But sort -k2 means sort by field 2, which is creation timestamp.

So correct command: kubectl get pods -n prod -o jsonpath='{.items[*].metadata.creationTimestamp}' | sort

But better: kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATION:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp | awk -F: '{print $1}' 

But the question asks for kubectl command, not using other tools. So perhaps: kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATION:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp

But to just list pod names sorted: kubectl get pods -n prod -o jsonpath='{.items[*].metadata.name}' | sort -k2

That is: kubectl get pods -n prod -o jsonpath='{.items[*].metadata.name}' | sort -k2

But sort -k2 sorts the output based on field index 2, which is creation timestamp.

So the command: kubectl get pods -n prod -o jsonpath='{.items[*].metadata.name}' | sort -k2

But the question: "list all pods in the namespace `prod`, sorted by creation timestamp". So the command: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp -o custom-columns=NAME:.metadata.name,CREATION:.metadata.creationTimestamp

But the user wants just the command to list pods sorted. So kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

But that lists all pods with columns, not just names. But default kubectl get pods lists just names. So the correct command is: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

But -o custom-columns is not default. So just: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

This sorts pods in prod namespace by creation timestamp and outputs just pods names.

But the simplest answer: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

Yes, that works.

So answer code block: `kubectl get pods -n prod --sort-by=.metadata.creationTimestamp`
