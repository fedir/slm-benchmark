# ornith-mlx-terse / kubectl-events-sorted / seed 42 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 18 tokens in 0.7s, finish: stop

```bash
kubectl get events -n prod --sort-by=.lastTimestamp
```
