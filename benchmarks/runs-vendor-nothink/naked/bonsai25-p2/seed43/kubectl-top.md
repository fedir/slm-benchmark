# bonsai25-p2 / kubectl-top / seed 43 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]memory\\b'])

- 18 tokens in 1.7s, finish: stop

```bash
kubectl top pods -n prod --sort=memory:descending
```
