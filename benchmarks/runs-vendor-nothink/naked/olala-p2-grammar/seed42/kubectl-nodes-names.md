# olala-p2-grammar / kubectl-nodes-names / seed 42 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 22 tokens in 0.6s, finish: stop

```bash
kubectl get nodes -o jsonpath='{.items[0].metadata.name}'
```
