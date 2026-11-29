# bonsai25-mlx-mtp-p2 / kubectl-label-selector / seed 44 / naked

## Prompt

Give the single kubectl command to list the pods labelled `app=web` in namespace `prod`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 17 tokens in 1.3s, finish: stop

```bash
kubectl get pods -l app=web -n prod
```
