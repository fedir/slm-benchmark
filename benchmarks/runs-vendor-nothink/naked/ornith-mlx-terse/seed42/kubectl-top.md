# ornith-mlx-terse / kubectl-top / seed 42 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['top', '--sort-by[ =]memory\\b'])

- 90 tokens in 2.3s, finish: stop

```
kubectl get pods -n prod -o custom='{"pod": "POD", "cpu": "CPU", "mem": "MEMORY", "units": {"cpu": "milli", "mem": "bytes"}}' -s jsonpath='{range .items[*]}{"{.pod} {.cpu}m {.mem}n {"\n"}{end}' | sort -k3 -n
```
