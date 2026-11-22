# gemma-mlx-terse / kubectl-logs / seed 42 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['\\s-f\\b'])

- 22 tokens in 0.5s, finish: stop

```bash
kubectl logs -p api-0 -c app --tail=100
```
