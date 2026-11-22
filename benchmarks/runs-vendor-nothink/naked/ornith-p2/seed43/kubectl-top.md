# ornith-p2 / kubectl-top / seed 43 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['top', '--sort-by[ =]memory\\b'])

- 53 tokens in 1.6s, finish: stop

```
kubectl get pods -n prod -o custom-columns='POD=.metadata.name,MEMORY=.status.containerStatuses[*].memoryUsage,MEMORYU=.status.containerStatuses[*].memoryUsage' --sort-by='MEMORY'
```
