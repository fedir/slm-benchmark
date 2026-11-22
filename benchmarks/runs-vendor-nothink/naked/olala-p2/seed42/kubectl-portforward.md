# olala-p2 / kubectl-portforward / seed 42 / naked

## Prompt

Give the single kubectl command to forward local port 8080 to port 80 of the service `web` in namespace `staging`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 306 tokens in 3.3s, finish: stop

kubectl port-forward svc/web 8080:80 -n staging

Wait, no. The question: Give the single kubectl command to forward local port 8080 to port 80 of the service `web` in namespace `staging`.

We need to use 'kubectl port-forward' command. The syntax: kubectl port-forward svc/web 8080:80 -n staging.

So the command is: kubectl port-forward svc/web 8080:80 -n staging

But note: The question says "service web in namespace staging". So the service name is 'web', namespace is 'staging'. The port-forward goes from localhost:8080 to the service's port 80.

Therefore the correct command is:

kubectl port-forward svc/web 8080:80 -n staging

But the correct command is without quoting? Let's check.

Standard syntax: kubectl port-forward [OPTIONS] SERVICE [PORT]:[TARGET] [NAMESPACE]

So: kubectl port-forward svc/web 8080:80 -n staging

Yes. So final answer: that exact string.

But ensure exact command: kubectl port-forward svc/web 8080:80 -n staging

Yes.

Thus code block: exactly that string.
