# ornith-p2 / kubectl-rollout-restart / seed 44 / naked

## Prompt

Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 18 tokens in 0.7s, finish: stop

```
kubectl rollout restart deployment/api -n prod --restart.strategy=rolling
```
