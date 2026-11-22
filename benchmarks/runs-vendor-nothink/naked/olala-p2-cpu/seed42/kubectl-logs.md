# olala-p2-cpu / kubectl-logs / seed 42 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?app\\b'])

- 209 tokens in 3.3s, finish: stop

kubectl logs -f api-0 -l app=app --tail=100

But the user wants exactly ONE command that streams the last 100 log lines of container 'app' in pod 'api-0'. The command kubectl logs -f -l app=app will show logs, but it's not limited to last 100. They want the last 100 lines. There is no built-in flag for tailing last N lines. The command kubectl logs -f api-0 -l app=app --tail=100 is valid. So the command is:

kubectl logs -f api-0 -l app=app --tail=100

That streams the last 100 lines of logs in the pod named api-0 for container app.

Yes. So I will output exactly that.
