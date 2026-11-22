# olala-p2-cpu / kubectl-scale / seed 43 / naked

## Prompt

Give the single kubectl command to scale the deployment `web` in namespace `staging` to 5 replicas. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 22 tokens in 1.5s, finish: stop

```bash
kubectl scale deployment web --replicas=5 -n staging
```
