# olala-p2-q8safe / kubectl-pods-sorted / seed 44 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 238 tokens in 2.9s, finish: stop

kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp

Wait that's long. Let's try standard:

kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

Shorter:

kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

But maybe use --sort-by=.metadata.creationTimestamp is better.

Actually standard command: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

Yes that works.

So output: exactly the command.

But code block: only that line inside triple backticks? No the user said "Reply with ONLY the command in a code block". So code block with the command.

Command: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

Yes.

So final answer: kubectl get pods -n prod --sort-by=.metadata.creationTimestamp

In a code block.

I'll write:

``` 
kubectl get pods -n prod --sort-by=.metadata.creationTimestamp
```
