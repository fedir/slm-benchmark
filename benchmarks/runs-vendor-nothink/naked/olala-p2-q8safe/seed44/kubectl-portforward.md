# olala-p2-q8safe / kubectl-portforward / seed 44 / naked

## Prompt

Give the single kubectl command to forward local port 8080 to port 80 of the service `web` in namespace `staging`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 138 tokens in 1.8s, finish: stop

kubectl port-forward service/web 8080:80 -n staging

Wait but the user said 'shortest correct command'. Usually, the shortest is:

kubectl port-forward service/web 8080:80 -n staging

But actually port-forward syntax is: kubectl port-forward <service> <host:port> -n <namespace>

So the command is:

kubectl port-forward service/web 8080:80 -n staging

That's it. Let's output it in a code block.
