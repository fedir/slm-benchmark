# olala-p2-grammar / kubectl-rollout-restart / seed 42 / naked

## Prompt

Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 14 tokens in 0.5s, finish: stop

```bash
kubectl rollout restart deployment/api -n prod
```
