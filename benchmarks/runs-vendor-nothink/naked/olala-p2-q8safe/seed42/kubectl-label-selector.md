# olala-p2-q8safe / kubectl-label-selector / seed 42 / naked

## Prompt

Give the single kubectl command to list the pods labelled `app=web` in namespace `prod`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 64 tokens in 1.0s, finish: stop

kubectl get pods -n prod -l app=web
