# olala-p2-cpu / kubectl-nodes-names / seed 42 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 20 tokens in 1.2s, finish: stop

kubectl get nodes -o jsonpath='{.items[*].metadata.name}'

