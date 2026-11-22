# olala-p2-cpu / kubectl-top / seed 42 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 268 tokens in 4.0s, finish: stop

```bash
kubectl top pods -n prod --sort-by=memory
```

Wait, I need to ensure it only shows CPU and memory usage, sorted by memory. The correct command to show CPU and memory usage of pods in namespace 'prod', sorted by memory is indeed 'kubectl top pods -n prod --sort-by=memory'. However, I must check: 'top pods' shows CPU and memory usage. The sort is by memory. So the command is correct. There's no need for extra flags. But is 'sort-by=memory' correct? According to kubectl top docs, yes. So the command is:

kubectl top pods -n prod --sort-by=memory

However, maybe the user wants CPU and memory usage separately? But the question: "Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory." Typically, 'kubectl top pods' shows both CPU and memory. And it is sorted by memory. So it's correct. So final answer: 

```bash
kubectl top pods -n prod --sort-by=memory
```

I'll output that in a single code block with nothing else.
