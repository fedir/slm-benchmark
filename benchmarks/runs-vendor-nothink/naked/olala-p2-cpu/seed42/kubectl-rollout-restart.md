# olala-p2-cpu / kubectl-rollout-restart / seed 42 / naked

## Prompt

Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 669 tokens in 8.3s, finish: stop

kubectl rollout restart deployment/api -n prod

Wait, 'kubectl rollout restart' is a command? Actually, to restart a deployment in a rolling manner in a specific namespace, you'd use `kubectl rollout restart deployment/api -n prod`. But the syntax: `kubectl rollout restart` applies to the target. So the command is `kubectl rollout restart deployment/api -n prod`. Is there a simpler way? Some people use `kubectl delete -f` but that's not rolling. So the correct command is `kubectl rollout restart deployment/api -n prod`. But the user asks for a single command. The command is `kubectl rollout restart deployment/api -n prod`. So I'll output that in a code block.

But wait, does `kubectl rollout restart` require the deployment name? Or the object? The correct syntax: `kubectl rollout restart deployment/api -n prod` is valid? Let me check: To restart a rollout in a rolling manner, you specify the deployment and the namespace. The command is indeed: `kubectl rollout restart deployment/api -n prod`. However, I'm not entirely sure if `-n prod` is needed; usually you specify the namespace. Let me confirm: `kubectl rollout restart` for a deployment in a namespace. So `kubectl rollout restart deployment/api -n prod`. Yes. So the command is correct. So I'll output that. But the user wants the command. Yes.

The command: `kubectl rollout restart deployment/api -n prod`

Now, is it 'deployment/api' or 'api'? The user said "deployment `api` in namespace `prod`". So the deployment name is 'api', but the namespace is 'prod'. So the correct deployment name is `api`, but maybe that is ambiguous? But assuming the deployment name is 'api'. So the command is `kubectl rollout restart deployment/api -n prod`? No, the correct syntax is `kubectl rollout restart deployment/api`? Actually, if the deployment is named 'api', then we don't include 'deployment' in the name. The object name is just the deployment name. So `deployment/api` would be wrong. The correct syntax is `kubectl rollout restart api -n prod`. Wait, the deployment name is 'api'. So `api` is the name. So the command should be `kubectl rollout restart api -n prod`. But the question says "deployment `api`". So the deployment name is 'api'. So the command is `kubectl rollout restart api -n prod`.

But is the namespace part correct? So the correct command: `kubectl rollout restart api -n prod`.

I think the user wants to restart the deployment named 'api' in namespace 'prod' with rolling. So the command is `kubectl rollout restart api -n prod`. Yes.

Thus, the single command is: `kubectl rollout restart api -n prod`.

Now, the code block. The user says "Give the single kubectl command to restart the deployment `api` in namespace `prod` with a rolling restart. Reply with ONLY the command in a code block." So the command is: `kubectl rollout restart api -n prod`.

Yes. So I'll output that in a code block.
