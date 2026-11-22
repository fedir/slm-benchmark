# ornith-p2 / kubectl-pods-sorted / seed 44 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 18 tokens in 0.7s, finish: stop

```
kubectl get pods -n prod --sort-by=.metadata.creationTimestamp
```
