# olala-p2 / kubectl-rollout-restart / seed 42 / naked

## Prompt

Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 85 tokens in 1.2s, finish: stop

kubectl rollout restart deployment/api -n prod

Wait, actually the correct command is:

kubectl rollout restart deployment/api -n prod

But to be precise for a rolling restart, it's:

kubectl rollout restart deployment/api -n prod

That's the single command. So I should put it in a code block.
