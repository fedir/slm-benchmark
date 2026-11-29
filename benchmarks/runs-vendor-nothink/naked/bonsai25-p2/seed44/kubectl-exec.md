# bonsai25-p2 / kubectl-exec / seed 44 / naked

## Prompt

Give the single kubectl command to run the command `ls /data` in the container `db` of the pod `db-0` in namespace `data`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 21 tokens in 1.9s, finish: stop

```bash
kubectl exec -n data db-0 --container=db -- ls /data
```
