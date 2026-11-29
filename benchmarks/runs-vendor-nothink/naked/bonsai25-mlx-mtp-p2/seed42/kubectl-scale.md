# bonsai25-mlx-mtp-p2 / kubectl-scale / seed 42 / naked

## Prompt

Give the single kubectl command to scale the deployment `web` in namespace `staging` to 5 replicas. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 18 tokens in 1.3s, finish: stop

```bash
kubectl scale deployment web -n staging --replicas=5
```
