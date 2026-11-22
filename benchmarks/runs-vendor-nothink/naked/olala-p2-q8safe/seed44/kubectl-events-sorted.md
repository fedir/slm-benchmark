# olala-p2-q8safe / kubectl-events-sorted / seed 44 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]\\S*lastTimestamp\\b'])

- 22 tokens in 0.6s, finish: stop

kubectl get events -n prod -o wide | sort -k5 -r

