# ornith-p2 / kubectl-nodes-names / seed 44 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 28 tokens in 1.0s, finish: stop

```
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{ " "}{end}'
```
