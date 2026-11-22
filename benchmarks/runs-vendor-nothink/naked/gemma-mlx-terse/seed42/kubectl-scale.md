# gemma-mlx-terse / kubectl-scale / seed 42 / naked

## Prompt

Give the single kubectl command to scale the deployment `web` in namespace `staging` to 5 replicas. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 210 tokens in 4.7s, finish: stop

```bash
kubectl scale deployment web -n staging --replicas=5
```
