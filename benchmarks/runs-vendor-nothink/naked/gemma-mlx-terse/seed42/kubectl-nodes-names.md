# gemma-mlx-terse / kubectl-nodes-names / seed 42 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 252 tokens in 5.5s, finish: stop

```bash
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'
```
