# olala-p1 / kubectl-portforward / seed 42 / naked

## Prompt

Give the single kubectl command to forward local port 8080 to port 80 of the service `web` in namespace `staging`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 79 tokens in 1.1s, finish: stop

kubectl port-forward svc/web 8080:80 -n staging

Wait, there's a service named `web`. What if it doesn't exist? But the user asked for the command to forward. So we just output the command as per the question.

Thus: 

kubectl port-forward svc/web 8080:80 -n staging
