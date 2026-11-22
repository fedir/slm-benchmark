# olala-7a1b-q6k-terse / kubectl-logs / seed 42 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?app\\b'])

- 199 tokens in 2.3s, finish: stop

```bash
kubectl logs -f api-0 -l app=app --tail=100
```

But wait, I need to double-check the syntax. The command to stream logs of a container in a pod is:

`kubectl logs -f <pod_name> -c <container_name> --tail=100`

Here, pod is api-0 and container is app. So:

`kubectl logs -f api-0 -c app --tail=100`

Yes, that is correct. 

But the user asked for "last 100 log lines of container `app` in pod `api-0`". So the command should be:

```bash
kubectl logs -f api-0 -c app --tail=100
```

Now I'll output that in a code block.

```bash
kubectl logs -f api-0 -c app --tail=100
```
