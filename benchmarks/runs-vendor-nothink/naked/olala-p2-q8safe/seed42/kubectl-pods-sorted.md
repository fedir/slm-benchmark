# olala-p2-q8safe / kubectl-pods-sorted / seed 42 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]\\.?metadata\\.creationTimestamp'])

- 26 tokens in 0.6s, finish: stop

kubectl get pods -n prod -o custom-columns=metadata:metadata --sort-by=.metadata.created

