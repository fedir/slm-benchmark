# ornith-mlx-terse / kubectl-portforward / seed 42 / naked

## Prompt

Give the single kubectl command to forward local port 8080 to port 80 of the service `web` in namespace `staging`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 21 tokens in 0.8s, finish: stop

```
kubectl port-forward -n staging svc/web 8080:80
```
