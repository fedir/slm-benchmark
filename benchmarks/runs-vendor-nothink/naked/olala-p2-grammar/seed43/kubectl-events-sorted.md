# olala-p2-grammar / kubectl-events-sorted / seed 43 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]\\S*lastTimestamp\\b'])

- 29 tokens in 0.6s, finish: stop

```bash
kubectl get events -n prod -o json | jq -s 'sort_by(.lastTimestamp) | reverse'
```
