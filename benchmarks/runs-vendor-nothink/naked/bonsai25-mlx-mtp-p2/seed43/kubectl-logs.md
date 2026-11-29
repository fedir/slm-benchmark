# bonsai25-mlx-mtp-p2 / kubectl-logs / seed 43 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 22 tokens in 1.5s, finish: stop

```bash
kubectl logs api-0 -c app --tail=100 -f
```
