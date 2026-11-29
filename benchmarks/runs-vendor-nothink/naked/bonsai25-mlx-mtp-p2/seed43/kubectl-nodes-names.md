# bonsai25-mlx-mtp-p2 / kubectl-nodes-names / seed 43 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 29 tokens in 1.7s, finish: stop

```bash
kubectl get nodes -o jsonpath='{range .items}{.metadata.name}{"\n"}{end}'
```
