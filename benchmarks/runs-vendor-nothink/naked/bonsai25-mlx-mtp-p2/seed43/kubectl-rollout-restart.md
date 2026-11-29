# bonsai25-mlx-mtp-p2 / kubectl-rollout-restart / seed 43 / naked

## Prompt

Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 14 tokens in 1.3s, finish: stop

```bash
kubectl rollout restart deployment/api -n prod
```
