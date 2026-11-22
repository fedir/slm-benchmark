# ornith-mlx-terse / kubectl-scale / seed 42 / naked

## Prompt

Give the single kubectl command to scale the deployment `web` in namespace `staging` to 5 replicas. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 17 tokens in 0.6s, finish: stop

```
kubectl scale deployment web -n staging --replicas=5
```
