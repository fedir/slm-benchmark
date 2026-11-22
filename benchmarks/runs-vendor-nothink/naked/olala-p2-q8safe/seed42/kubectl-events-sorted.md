# olala-p2-q8safe / kubectl-events-sorted / seed 42 / naked

## Prompt

Give the single kubectl command to list the events in namespace `prod` sorted by their last timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 273 tokens in 3.1s, finish: stop

kubectl get events -n prod -o custom-columns=lastTimestamp:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp -n prod
Wait, need to sort by last timestamp, not creation. The events list has fields like 'lastTimestamp' for some? Actually, by default 'kubectl get events' shows events with fields like 'lastTimestamp', but how to sort? By default, 'kubectl get events -n prod' already sorts by creation time? Let's check: In kubectl get events -o wide: it shows lastTimestamp. But sorting by last timestamp: use --sort-by=lastTimestamp? Actually, kubectl events can be sorted by 'lastTimestamp' if we use that field.

The command: kubectl get events -n prod --sort-by=.lastTimestamp

But .lastTimestamp? Not sure. Usually, events include 'lastTimestamp' as a field. So to sort by that field:

kubectl get events -n prod --sort-by=lastTimestamp

But need namespace explicitly: -n prod. So:

kubectl get events -n prod --sort-by=lastTimestamp

This sorts by the last timestamp field. Yes. So that's the command.

Now output in code block.
