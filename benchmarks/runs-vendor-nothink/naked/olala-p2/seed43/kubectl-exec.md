# olala-p2 / kubectl-exec / seed 43 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['\\bdb-0\\b', '-c[ =]?db\\b'])

- 506 tokens in 5.4s, finish: stop

```bash
kubectl exec -n data -p -- ls /data
```

Wait, need to check: The user asks for kubectl command to run ls /data in the container db of pod db-0 in namespace data. So kubectl exec -n data -c db -- ls /data . Or kubectl exec -it pod-name -- command? They want namespace data. So the namespace is 'data' and pod is db-0, container is db. So command: kubectl exec -n data -c db -- ls /data. That's the command. However, need to be careful: namespace data: exec -n data. Container: -c db. The pod is db-0, container db: that is correct. So final command: kubectl exec -n data -c db -- ls /data

But note: The user says: "kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`." So exec into the container db inside pod db-0 in namespace data. So kubectl exec -n data -c db-0? Wait: The pod is db-0. But we want container db of that pod. The container name is db? In the pod spec, container names can be specified. If the container named db is in the pod db-0. So we can use kubectl exec -n data -c db -p? Actually -c db -p? No: exec command takes container name. So the correct syntax: kubectl exec -n data -c db -p? No -p is for pipeline. Actually -p is a flag for exec: -p for 'print output to stdout' but default is to exec. Actually the exec command syntax: kubectl exec [OPTIONS] NAME -c CONTAINER COMMAND [ARG...] -n NAMESPACE. So we need -c db (container name). Namespace is data. Pod name: not needed because container is specified. So correct: kubectl exec -n data -c db -- ls /data. Yes. So the answer: kubectl exec -n data -c db -- ls /data

Now output in code block only. That is:

```bash
kubectl exec -n data -c db -- ls /data
```
