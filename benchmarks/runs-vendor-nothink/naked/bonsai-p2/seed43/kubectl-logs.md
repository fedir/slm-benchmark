# bonsai-p2 / kubectl-logs / seed 43 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?app\\b'])

- 23 tokens in 0.6s, finish: stop

```bash
kubectl logs -f -n api-0 pod app --tail=100
```
