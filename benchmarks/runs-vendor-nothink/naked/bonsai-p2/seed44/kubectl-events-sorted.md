# bonsai-p2 / kubectl-events-sorted / seed 44 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 19 tokens in 0.6s, finish: stop

```bash
kubectl get events -n prod --sort-by='.lastTimestamp'
```
