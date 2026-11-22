# olala-p2 / kubectl-exec / seed 42 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?db\\b', '-n[ =]?data\\b', '--\\s+ls\\s+/data\\b'])

- 258 tokens in 2.8s, finish: stop

```bash
kubectl exec -it db-0 -- namespace=data -- /bin/sh -c 'ls /data'
```

Wait, but the request says "Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`." So the command should be:

kubectl exec -it db-0 -n data -- ls /data

But the container is 'db', so -c db. So:

kubectl exec -it db-0 -n data -- -c 'ls /data'

But the command is to run ls /data in container db. So:

kubectl exec -it db-0 -n data -- ls /data

But to be safe, need to run as container 'db'. So the command is:

kubectl exec -it db-0 -n data -- ls /data

But the exec command: to run a command in container, the format is: kubectl exec [flags] <container> -- <command>

So the command: kubectl exec -it db-0 -n data -- ls /data

Yes.

So code block:

kubectl exec -it db-0 -n data -- ls /data
