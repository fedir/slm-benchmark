# olala-p2-q8safe / kubectl-rollout-restart / seed 42 / naked

## Prompt

Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 300 tokens in 3.5s, finish: stop

kubectl rollout restart deployment/api -n prod

Wait, actually the correct command is 'kubectl rollout restart deployment/api -n prod' is correct? Let's verify: The command to restart a deployment with a rolling restart is 'kubectl rollout restart deployment/<deployment-name> -n <namespace>'. So yes.

Thus the answer is:

kubectl rollout restart deployment/api -n prod

But maybe 'api' is the name of the deployment? Typically 'api' is the deployment name. So it's correct.

Thus output the command as code block.

But the user asked: "Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart."

Thus command: "kubectl rollout restart deployment/api -n prod" Wait, the deployment name is 'api'? Yes.

So final command:

kubectl rollout restart deployment/api -n prod

So output exactly that in a code block with no other content.

But in the code block: must be one line command. Yes.

Thus: [code block with that line]

But note: the correct command is 'kubectl rollout restart deployment/<name> -n <ns>'. So it's 'deployment/api' is okay. If the deployment is called 'api', then yes.

Thus the command is:

kubectl rollout restart deployment/api -n prod

So code block: 

```kubectl rollout restart deployment/api -n prod```
