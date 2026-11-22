# olala-p2-grammar / kubectl-pods-sorted / seed 44 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]\\.?metadata\\.creationTimestamp'])

- 38 tokens in 0.7s, finish: stop

```bash
kubectl get pods -n prod -o jsonpath='{.items[*].metadata.creationTimestamp}' | sort -r | head -n 100
```
