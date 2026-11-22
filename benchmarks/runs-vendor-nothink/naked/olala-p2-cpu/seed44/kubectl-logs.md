# olala-p2-cpu / kubectl-logs / seed 44 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?app\\b'])

- 24 tokens in 1.3s, finish: stop

kubectl logs -f api-0 -l app=app --tail=100

