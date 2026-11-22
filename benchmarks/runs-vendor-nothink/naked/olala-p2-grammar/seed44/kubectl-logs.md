# olala-p2-grammar / kubectl-logs / seed 44 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?app\\b'])

- 20 tokens in 0.5s, finish: stop

```bash
kubectl logs -f pod/api-0 --tail=100
```
