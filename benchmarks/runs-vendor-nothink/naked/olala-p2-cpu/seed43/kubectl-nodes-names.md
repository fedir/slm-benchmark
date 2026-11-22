# olala-p2-cpu / kubectl-nodes-names / seed 43 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 21 tokens in 1.3s, finish: stop

kubectl get nodes -o jsonpath='{.items[0].metadata.name}'

