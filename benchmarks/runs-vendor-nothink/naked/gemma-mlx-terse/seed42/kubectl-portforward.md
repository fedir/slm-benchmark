# gemma-mlx-terse / kubectl-portforward / seed 42 / naked

## Prompt

Give the single kubectl command to forward local port 8080 to port 80 of the service `web` in namespace `staging`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-n[ =]?staging\\b'])

- 253 tokens in 5.6s, finish: stop

```bash
kubectl port-forward svc/web staging 8080:80
```
