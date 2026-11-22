# ornith-p3 / kubectl-pods-sorted / seed 42 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 31 tokens in 1.0s, finish: stop

```
kubectl get pods -n prod -o custom-columns='METADATA.creationTimestamp,POD' --sort-by=.metadata.creationTimestamp
```
