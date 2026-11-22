# olala-p2 / kubectl-pods-sorted / seed 44 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 342 tokens in 3.7s, finish: stop

kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp
kubectl get pods -n prod -o wide --sort-by=.metadata.creationTimestamp

But the user wants exactly one kubectl command to list all pods in namespace prod sorted by creation timestamp. So the command would be:

kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

But that would sort by creation timestamp as a field? The default sorting is by name, but we can specify sort by. The correct command to list pods sorted by creation timestamp is: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

Alternatively, using -o custom-columns: etc. But the simplest is: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

But -o custom-columns can be used but not needed. The standard way is to sort by creation timestamp:

kubectl get pods -n prod -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.creationTimestamp}{"\n"}{end}' | sort

But that's complicated. The expected answer is likely to use 'kubectl get pods -n prod --sort-by=.metadata.creationTimestamp'.

Thus the command: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

But note that -n is namespace, and sort by. The correct command is: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

Thus final answer.
