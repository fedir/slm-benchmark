# olala-p2 / kubectl-logs / seed 44 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 900 tokens in 9.3s, finish: stop

kubectl logs -f api-0 -l app=app --tail=100

Wait, no, the requirement is: "stream (follow) the last 100 log lines of container `app` in pod `api-0`". Actually `kubectl logs` can do with `-p` for pod name? Wait, the command should be: `kubectl logs -f -p app-0?` No. Actually pod name is `api-0`. Container is `app`. So you need to specify pod and container.

The correct command is:

`kubectl logs -f api-0 -l app=app --tail=100`

But the question: "stream (follow) the last 100 log lines of container `app` in pod `api-0`". So you want logs for container app in pod api-0, and follow and limit to 100 lines.

Kubectl logs -f -p app? No, logs use `--container`? Actually: `kubectl logs <pod> -c <container> -f`. But using a label is easier: filter by label app=app. Then the command: `kubectl logs -f -l app=app --tail=100`. But the pod name is not needed because we filter container by label? Let's check.

kubectl logs -f api-0 -l app=app is not correct because -l is label, and you need to specify container app. Actually you need to filter logs by label app=app and then use -c? No. The labels are applied to pods, not to containers. So we use: `kubectl logs -f api-0 --tail=100 -l app=app` would get logs of pod api-0 that have label app=app? Actually label app is on pod? Not necessarily.

Better approach: Use `kubectl get pods api-0 -l app=app` but not necessary. The logs command with `--label` option: `kubectl logs -f -p api-0 -l app=app`? Not correct.

Let's check documentation: `kubectl logs` options: -f for follow, -p for pod? Actually -p is for pod? Wait: There is -p which is for pod? No. -p is for pod? Let me recall: kubectl logs: -f = follow, -p = pod? Actually no.

The correct command: `kubectl logs -f -l app=app --tail=100`. But it will look at all pods that have label app=app? The question is container `app` in pod `api-0`. The label might be on container? Typically pods are tagged with app label. The logs for container app in pod api-0: Use `kubectl logs -f api-0 -c app --tail=100` but this assumes container named app.

But the problem: They say container `app` in pod `api-0`. Usually containers have same name as pod? Actually pod may have multiple containers. But we only care container named `app`. The pod is api-0. Use `-c app` to specify container name. And filter logs? Not necessary.

So command: `kubectl logs -f api-0 -c app --tail=100`

Thus the answer is:

kubectl logs -f api-0 -c app --tail=100

But the question says "stream (follow) the last 100 log lines of container `app` in pod `api-0`". This matches: pod is api-0, container name is app, tail 100 lines. So command: `kubectl logs -f api-0 -c app --tail=100`

Thus the code block:

```
kubectl logs -f api-0 -c app --tail=100
```

Now ensure no extra spaces: The correct syntax is: `kubectl logs -f <pod> -c <container> --tail=100`. So final answer: 

kubectl logs -f api-0 -c app --tail=100

Now code block with that.
