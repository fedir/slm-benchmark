# olala-p1 / kubectl-exec / seed 42 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?db\\b'])

- 340 tokens in 3.7s, finish: stop

kubectl exec -n data -p db-0 -- /bin/sh -c 'ls /data'
Wait, the problem says: run the command ls /data in the container db of pod db-0 in namespace data. So, we need to exec into the container in the namespace. Use exec with -n data for namespace, and -p db-0 to target the pod. The command: kubectl exec -n data -p db-0 -- ls /data
But wait: the pod name is 'db-0', container name is 'db' inside that pod? The problem says: container db of the pod db-0. So we need to exec into container named db in namespace data. So: kubectl exec -n data -p db-0 -- /bin/sh -c 'ls /data'. But the exec command is just ls? Actually, you can use /bin/sh to list files? But the command to exec ls inside the container is just 'ls'? Since the container is running and we can run ls directly in shell. But to be safe, you can run: kubectl exec -n data -p db-0 -- ls /data. Yes, it's correct. So final command: kubectl exec -n data -p db-0 -- ls /data. However, the user wants the command to run ls /data inside the container, so kubectl exec -n data -p db-0 -- ls /data. It is correct. So I will output that.
