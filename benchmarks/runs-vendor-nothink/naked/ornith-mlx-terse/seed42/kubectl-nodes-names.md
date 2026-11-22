# ornith-mlx-terse / kubectl-nodes-names / seed 42 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-o[ =]?jsonpath'])

- 23 tokens in 0.8s, finish: stop

```
kubectl get nodes --no-headers -o custom-columns="NODES:metadata.name"
```
