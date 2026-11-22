# olala-p2 / kubectl-logs / seed 43 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 198 tokens in 2.3s, finish: stop

kubectl logs -f api-0 -c app -n default --tail=100

Wait, but the user said "stream (follow) the last 100 log lines of container app in pod api-0". Usually you can do:

kubectl logs -f pod-api-0 -c app --tail=100

But the exact names: Pod name is api-0, container is app. Usually namespace not given, default. So command: kubectl logs -f api-0 -c app --tail=100

But note: -n default not needed if default namespace is assumed.

However, the user wants "single kubectl command". So the correct command:

kubectl logs -f api-0 -c app --tail=100

Yes. That's it.
