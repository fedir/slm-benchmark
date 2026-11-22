# ornith-p2 / kubectl-nodes-names / seed 42 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 22 tokens in 0.8s, finish: stop

```
kubectl get nodes --no-headers --output=jsonpath --output-columns=metadata.name
```
