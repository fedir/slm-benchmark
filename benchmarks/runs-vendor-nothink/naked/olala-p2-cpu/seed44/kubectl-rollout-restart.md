# olala-p2-cpu / kubectl-rollout-restart / seed 44 / naked

## Prompt

Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 402 tokens in 5.6s, finish: stop

kubectl rollout restart deployment/api --namespace=prod --record

Wait, but the user asked for a rolling restart. The correct command for rolling restart is:

kubectl rollout restart deployment/api --namespace=prod --record

But the user might need the flag --force? Rolling restart is a natural restart without removing pods. Actually, the 'rolling restart' is automatically handled by kubectl rollout restart. The correct command is:

kubectl rollout restart deployment/api --namespace=prod --record

But the question: "Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart." Rolling restart is a command that does a rolling restart. So the command is:

kubectl rollout restart deployment/api --namespace=prod --record

But the user wants a single command. There's no parameter for 'rolling' in the command - it's the flag. So the command is:

kubectl rollout restart deployment/api --namespace=prod

But some might need --record to mark the revision. So I think the minimal command is:

kubectl rollout restart deployment/api --namespace=prod

But I'm not sure if that's exactly rolling restart or just a restart. Actually, rolling restart is the feature. Let's check the kubectl documentation. Yes, the command is:

kubectl rollout restart deployment/api --namespace=prod

But is there a flag to indicate rolling? The --record flag is for recording the revision. Rolling restart implies that it's a new revision. The correct command is:

kubectl rollout restart deployment/api --namespace=prod --record

But the question says "restart the deployment ... with a rolling restart". So maybe the correct command is:

kubectl rollout restart deployment/api --namespace=prod

But I think including --record is standard. The user didn't ask for it. So probably:

kubectl rollout restart deployment/api --namespace=prod

I'll go with that.
