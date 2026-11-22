# olala-p2-cpu / kubectl-exec / seed 42 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?db\\b'])

- 653 tokens in 8.2s, finish: stop

```bash
kubectl exec -n data -- db-0 -- ls /data
```

Note: The namespace is provided as `data` in the question, but the pod name is `db-0`. The container name is implied by the container in the pod? Usually in a pod you run a container named 'db' but the question says container 'db'. It likely expects the container name 'db'. So command: 

```
kubectl exec -n data -- pod_name -- container_name -- command
```

But question says: "run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`". So container 'db' in pod 'db-0' in namespace 'data'. The command inside container: ls /data.

The kubectl exec command: `kubectl exec -n <namespace> <pod> -c <container> -it -- <command>`? Wait, actually kubectl exec syntax: `kubectl exec -n <namespace> <pod> -c <container> -- <command>`. It can be used like: `kubectl exec -n data -it db-0 -c db -- ls /data`. But the container name is db.

Thus: `kubectl exec -n data -it db-0 -c db -- ls /data`. But does it need -it? Not sure but command is `ls /data` inside container. Without -it might be okay but often -it is used for interactive. But question just says run command. So `kubectl exec -n data -c db -p db-0`? Actually the syntax: `kubectl exec [options] <container> [container> -- command`.

Let me check typical usage: 

Example: `kubectl exec -n myns -c mycontainer mypod -it -- mycommand`. In this case: namespace = data, pod name = db-0, container = db, command = ls /data.

So: `kubectl exec -n data -c db db-0 -it -- ls /data` is probably correct.

But the problem says "the container db". So -c db.

Thus final command: `kubectl exec -n data -c db db-0 -- ls /data`

Actually, the order of args: `-n data` namespace. `-c db` container. `db-0` pod. `--` to separate options from args? Actually syntax: `kubectl exec [OPTIONS] CONTAINER COMMAND [args...]` So `kubectl exec -n data -c db db-0 -- ls /data` is correct.

Yes, that's the command.

So answer is exactly that.

But the question says "Reply with ONLY the command in a code block." So only the command string in a code block.

Thus code block:

```bash
kubectl exec -n data -c db db-0 -- ls /data
```

But we need to ensure quoting? Usually it's fine.

I'll output just that in a code block.
