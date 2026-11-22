# olala-p2-grammar / kubectl-portforward / seed 43 / naked

## Prompt

Give the single kubectl command to forward local port 8080 to port 80 of the service `web` in namespace `staging`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 22 tokens in 0.6s, finish: stop

```bash
kubectl port-forward svc/web -n staging 8080:80
```
