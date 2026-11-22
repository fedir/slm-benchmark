# ornith-mlx-terse / kubectl-exec / seed 42 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?db\\b', '--\\s+ls\\s+/data\\b'])

- 23 tokens in 0.8s, finish: stop

```
kubectl exec -n data db-0-db -- sh -c "ls /data"
```
