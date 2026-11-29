# bonsai25-mlx-mtp-p2 / kubectl-pods-sorted / seed 43 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 19 tokens in 1.4s, finish: stop

```bash
kubectl get pods -n prod --sort-by=.metadata.creationTimestamp
```
