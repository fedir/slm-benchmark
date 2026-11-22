# ornith-p1 / kubectl-top / seed 42 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]memory\\b'])

- 21 tokens in 0.8s, finish: stop

```bash
kubectl top pods -n prod --sort-by='container.memory(used)'
```
