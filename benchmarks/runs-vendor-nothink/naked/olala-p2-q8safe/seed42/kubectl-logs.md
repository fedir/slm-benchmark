# olala-p2-q8safe / kubectl-logs / seed 42 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?app\\b'])

- 548 tokens in 5.9s, finish: stop

```bash
kubectl logs -f api-0 -l app=app --tail=100
```

Note: Actually the correct command for streaming logs is `kubectl logs -f api-0 --tail=100`. But there's a simpler command to get the last 100 lines: `kubectl logs api-0 -f --tail=100`. However, the most direct is `kubectl logs -f api-0 --tail=100`. But I'm not entirely sure about the exact syntax. Actually, the common way is `kubectl logs -f <pod> --tail=100`. So the command is `kubectl logs -f api-0 --tail=100`. Let's go with that. Wait, no: the standard way to follow logs and show last 100 is `kubectl logs -f api-0 --tail=100`. Yes.

The user asked: "single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`". So it's `kubectl logs -f -l app=app`? No, wait: the container name is 'app' not the label. The container is named 'app', but the pod is 'api-0'. So the command: `kubectl logs -f api-0 --tail=100`. But this doesn't filter by container name. We want logs from container 'app' in pod 'api-0'. So we should filter by container name. The container name is 'app', so perhaps `kubectl logs -f api-0 --tail=100` might include container logs if there are multiple containers. Better: `kubectl logs -f api-0 -c app --tail=100`. So the command would be `kubectl logs -f api-0 -c app --tail=100`. That filters the container 'app'. Yes. So the correct command is that.

Thus final code:

```bash
kubectl logs -f api-0 -c app --tail=100
```

But let's check: the user wants to stream the last 100 log lines of container 'app' in pod 'api-0'. So we need to filter for container 'app'. Use `-c app`. So yes.

Thus the command is:

```bash
kubectl logs -f api-0 -c app --tail=100
```
