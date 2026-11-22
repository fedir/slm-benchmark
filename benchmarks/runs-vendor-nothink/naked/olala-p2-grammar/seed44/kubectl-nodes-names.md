# olala-p2-grammar / kubectl-nodes-names / seed 44 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 20 tokens in 0.5s, finish: stop

```bash
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'
```
