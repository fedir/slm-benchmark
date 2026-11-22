# olala-p2-q8safe / kubectl-exec / seed 43 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 183 tokens in 2.3s, finish: stop

```bash
kubectl exec -n data -c db db-0 -- ls /data
```
But the user asked: "Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block." The command: exec into pod db-0 container db, with -n data namespace, so the command is: kubectl exec -n data -c db db-0 -- ls /data. But is there a need for --? Yes, because exec passes the command directly to container's shell. So: kubectl exec -n data -c db db-0 -- ls /data.

One code block only. So output:

```
kubectl exec -n data -c db db-0 -- ls /data
```
