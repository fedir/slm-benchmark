# olala-p2 / kubectl-rollout-restart / seed 44 / naked

## Prompt

Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 359 tokens in 3.9s, finish: stop

kubectl rollout restart deployment/api --namespace=prod --record

Wait, but the user asked for a rolling restart. The correct command for rolling restart is:

kubectl rollout restart deployment/api --namespace=prod --record

But the user might need the flag --force? Rolling restart is a natural restart without restart, but actually rolling restarts are for rolling updates. So yes, the command is:

kubectl rollout restart deployment/api --namespace=prod --record

But the user wants ONLY the command. The command includes the namespace. The correct command is:

kubectl rollout restart deployment/api --namespace=prod

But --record is not required. However, the command should be:

kubectl rollout restart deployment/api --namespace=prod

Yes, that's a rolling restart. So the answer is:

kubectl rollout restart deployment/api --namespace=prod

But the user said rolling restart. Rolling restart is the same as rollout restart. So the correct command is as above.

The user might want the correct command to restart a deployment with a rolling restart. The command is: kubectl rollout restart deployment/api --namespace=prod

Thus, the code block:

kubectl rollout restart deployment/api --namespace=prod

But sometimes there is a 'deployment/api' not 'api'. Wait, in kubectl, the deployment name is 'api', so 'deployment/api'? Or the deployment name is 'api'? Usually, the deployment name is 'api', so the command is correct.

Thus, the final answer is the code block with the command. So the code block:

kubectl rollout restart deployment/api --namespace=prod

Now, the user wants the command exactly. So answer in code block only.
