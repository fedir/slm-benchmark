# bonsai25-mlx-mtp-p2 / kubectl-events-sorted / seed 42 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]\\S*lastTimestamp\\b'])

- 19 tokens in 1.3s, finish: stop

```bash
kubectl get events -n prod --sort-by=.metadata.creationTimestamp
```
