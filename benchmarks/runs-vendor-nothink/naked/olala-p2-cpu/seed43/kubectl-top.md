# olala-p2-cpu / kubectl-top / seed 43 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 443 tokens in 6.8s, finish: stop

kubectl top pods -n prod --sort-by=memory

Wait, but the user wants only one command to show CPU and memory usage of pods in namespace 'prod' sorted by memory. The standard command for top pods by resource usage is kubectl top pods -n prod. Sorting by memory: we can do kubectl top pods -n prod --sort-by=memory. The user wants to see both CPU and memory, but 'kubectl top pods' shows both. So the command is: kubectl top pods -n prod --sort-by=memory

But the user asked: "Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory." So the command should include --sort-by=memory. So the correct command: kubectl top pods -n prod --sort-by=memory

But the user might want CPU and memory only? But top pods shows both. So yes.

I'll output that. But need to ensure correct quoting? Not needed. So: kubectl top pods -n prod --sort-by=memory

But the user said "sorted by memory", so use --sort-by=memory. Yes.

Thus the command: kubectl top pods -n prod --sort-by=memory

Now I need to put that in a code block. But the user said "only the command". So code block with that command.

Wait, but the user wants only the command inside the code block. So code block with that command.

So answer: 

``` 
kubectl top pods -n prod --sort-by=memory
```

But the user said "single kubectl command". The command is "kubectl top pods -n prod --sort-by=memory". Yes.

Check: The namespace is 'prod'. The command includes -n prod. The sort by memory.

Yes.

Thus I output the command in a code block.

I need to be precise: the command should be: kubectl top pods -n prod --sort-by=memory

I'll output that inside a code block.
