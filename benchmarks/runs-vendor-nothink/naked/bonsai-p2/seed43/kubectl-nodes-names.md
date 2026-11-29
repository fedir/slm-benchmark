# bonsai-p2 / kubectl-nodes-names / seed 43 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['metadata\\.name'])

- 22 tokens in 0.6s, finish: stop

```bash
kubectl get nodes --no-headers -o jsonpath='{.spec nodeName}'
```
