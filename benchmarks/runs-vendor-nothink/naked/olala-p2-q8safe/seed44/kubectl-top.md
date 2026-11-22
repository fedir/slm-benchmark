# olala-p2-q8safe / kubectl-top / seed 44 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 277 tokens in 3.2s, finish: stop

```bash
kubectl top pod -n prod --sort-by=memory
```

Wait but the user asks "CPU and memory usage of the pods in namespace `prod`, sorted by memory." The kubectl command to show CPU and memory usage of pods sorted by memory? Actually 'kubectl top' only shows CPU and memory usage by default, but sorting can be done with --sort-by. However 'kubectl top pod -n prod' will list pods with CPU and memory. To sort by memory, add --sort-by=memory. So the command: kubectl top pods -n prod --sort-by=memory

But 'kubectl top pod' is a common alias? Actually 'kubectl top pods' is correct? Let's check. The official command is 'kubectl top pods' (plural) to show resources for pods. So the command: `kubectl top pods -n prod --sort-by=memory`. That should work. However the user specifically says "CPU and memory usage" but 'kubectl top pods' shows both. So that should be fine. So final command: `kubectl top pods -n prod --sort-by=memory`

Thus I will output:

```bash
kubectl top pods -n prod --sort-by=memory
```
