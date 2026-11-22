# olala-p2-q8safe / kubectl-label-selector / seed 44 / naked

## Prompt

Give the single kubectl command to list the pods labelled `app=web` in namespace `prod`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 21 tokens in 0.6s, finish: stop

```bash
kubectl get pods -l app=web -n prod
```
