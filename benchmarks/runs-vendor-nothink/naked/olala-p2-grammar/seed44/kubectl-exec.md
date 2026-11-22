# olala-p2-grammar / kubectl-exec / seed 44 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['-c[ =]?db\\b', '-n[ =]?data\\b'])

- 21 tokens in 0.5s, finish: stop

```bash
kubectl exec -it db-0-data-pod -- ls /data
```
