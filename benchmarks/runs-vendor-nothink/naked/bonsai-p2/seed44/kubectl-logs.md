# bonsai-p2 / kubectl-logs / seed 44 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?app\\b'])

- 28 tokens in 0.7s, finish: stop

```bash
kubectl logs -f pod/api-0 --container-name=app -n default --tail=100
```
