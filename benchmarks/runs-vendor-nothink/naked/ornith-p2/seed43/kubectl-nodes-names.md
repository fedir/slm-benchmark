# ornith-p2 / kubectl-nodes-names / seed 43 / naked

## Prompt

Give the single kubectl command that prints only the names of all nodes in the cluster, using jsonpath output. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 104 tokens in 2.7s, finish: stop

```
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{range .status.conditions[?(@.type=="Ready")]}{?}{"\tReady"}{end}{range .status.conditions[?(@.type=="NotReady")]}{?}{"\tNotReady"}{end}{?}}{range .items[*]}{?}{/}{"\n"}{.metadata.name}{end}{?}{\n}{end}'
```
