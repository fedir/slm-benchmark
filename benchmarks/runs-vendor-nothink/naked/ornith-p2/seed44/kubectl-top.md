# ornith-p2 / kubectl-top / seed 44 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['top', '--sort-by[ =]memory\\b'])

- 96 tokens in 2.6s, finish: stop

```
kubectl get pods -n prod -o custom-columns='POD:.metadata.name,MEM:.status.containerInfo[*].memoryUsage,CPUS:.status.containerInfo[*].cpuUsage' -o json | jq -r '.items[] | {name: .metadata.name, mem: .mem, cpu: .cpu} | "name=\(.name) mem=\(.mem) cpu=\(.cpu)"' | sort -k2 -rn
```
