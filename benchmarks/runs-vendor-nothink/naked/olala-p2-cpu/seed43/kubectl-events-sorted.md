# olala-p2-cpu / kubectl-events-sorted / seed 43 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]\\S*lastTimestamp\\b'])

- 387 tokens in 5.3s, finish: stop

kubectl get events -n prod -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.message}{" "}{.lastTrigger.timestamp}{" "}{end}' | sort -k4
kubectl get events -n prod -o custom-columns=NAME:.metadata.name,MESSAGE:.message,TIMESTAMP:.lastTrigger.timestamp --sort-by=.metadata.creationTimestamp
But user wants a single command to list events sorted by last timestamp. The command: kubectl get events -n prod --sort-by=.lastTrigger.timestamp. But need to ensure sorted by last timestamp. kubectl get events -n prod -o jsonpath='...'. Might be messy. Better: kubectl get events -n prod -l 'application=...' No. Actually to sort events by timestamp, use --sort-by=.lastTrigger.timestamp? But default sort by creation timestamp? Actually events objects have fields .lastTrigger.timestamp maybe. According to K8s docs, events are sorted by creation time by default? Actually get events - sort by creation timestamp is default. To sort by last timestamp: use --sort-by=.lastTrigger.timestamp. Yes. So: kubectl get events -n prod --sort-by=.lastTrigger.timestamp -o wide? But just list. So command: kubectl get events -n prod --sort-by=.lastTrigger.timestamp. Or include -o jsonpath? But simplest: kubectl get events -n prod --sort-by=.lastTrigger.timestamp -o custom-columns=... No.

Better: kubectl get events -n prod --sort-by=.lastTrigger.timestamp. That should list events sorted by lastTrigger.timestamp. So the answer: kubectl get events -n prod --sort-by=.lastTrigger.timestamp

Let's output exactly that.
