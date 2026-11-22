# gemma-p1 / kubectl-events-sorted / seed 42 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['get', '\\bevents?\\b', '-n[ =]?prod\\b', '--sort-by[ =]\\S*lastTimestamp\\b'])

- 17 tokens in 0.4s, finish: stop

```bash
kubectl describe namespace prod --compact | grep "Events:"
```
