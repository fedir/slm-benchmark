# ornith-p3 / kubectl-top / seed 42 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['top'])

- 52 tokens in 1.4s, finish: stop

```
kubectl get pods -n prod -o custom-columns='POD:.metadata.name,MEM:.status.containerStatuses[*].memory,CPUC:.status.containerStatuses[*].cpu' -o wide --sort-by='memory'
```
