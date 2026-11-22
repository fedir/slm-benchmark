# olala-p2-grammar / kubectl-events-sorted / seed 44 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]\\S*lastTimestamp\\b'])

- 54 tokens in 0.9s, finish: stop

```bash
kubectl get events -n prod -o jsonpath='{range .items[?(@.op=="Deleted")]|end}'{.metadata.creationTimestamp}{".metadata.name"}{.lastTimestamp}''|sort -r | uniq
```
