# olala-p2-cpu / kubectl-exec / seed 43 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['\\bdb-0\\b'])

- 22 tokens in 1.3s, finish: stop

```bash
kubectl exec -n data -c db -- ls /data
```
