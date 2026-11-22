# olala-p2 / kubectl-label-selector / seed 42 / naked

## Prompt

Give the single kubectl command to list the pods labelled `app=web` in namespace `prod`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 204 tokens in 2.3s, finish: stop

kubectl get pods -l app=web -n prod

Wait, but the user asked for single kubectl command to list pods labelled app=web in namespace prod. The correct command is `kubectl get pods -l app=web -n prod` or `kubectl get pods -l app=web -n prod`. But they want a single command. Yes. I think `kubectl get pods -l app=web -n prod` is correct. However, the user might also want to include the namespace. So: `kubectl get pods -l app=web -n prod`. So I'll output that. But wait, is there a shorter way? Maybe `kubectl get pods -l app=web -n prod` is correct. Let's check: -l app=web, then -n prod for namespace. Yes. So the code block should contain that command.
