# olala-7a1b-q6k-terse / kubectl-exec / seed 42 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?db\\b'])

- 25 tokens in 0.6s, finish: stop

```bash
kubectl exec -it db-0-data -n data -- ls /data
```
