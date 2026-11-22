# olala-p2-q8safe / kubectl-top / seed 42 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: FAIL (hidden: missing ['--sort-by[ =]memory\\b'])

- 406 tokens in 4.5s, finish: stop

```bash
kubectl top pods -n prod
```
Note: The user asked for a single kubectl command to show CPU and memory usage of the pods in namespace 'prod', sorted by memory. The correct command is `kubectl top pods -n prod`. However, it shows both CPU and memory usage. The user wants CPU and memory usage sorted by memory. To sort by memory, we need to add `--sort-by memory`. But the command `kubectl top pods -n prod` will sort by memory by default? Actually `kubectl top` sorts by memory consumption. So the correct command is `kubectl top pods -n prod`. But the user specifically wants CPU and memory usage. The above command already shows both. The question: "Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory." The default `kubectl top` sorts pods by memory, showing both CPU and memory. So `kubectl top pods -n prod` is the right command. But to make sure it's sorted by memory, it's already sorted. So that's correct. However, there might be a need for `kubectl top pods -n prod --sort-by memory` but that's redundant. So I will output `kubectl top pods -n prod`. However, the user might expect `kubectl top pods -n prod` to show CPU and memory usage, and they are sorted by memory. Let's double-check. The `kubectl top` command by default sorts pods by memory usage. So yes. Therefore the command is `kubectl top pods -n prod`. I'll output that. But the assistant must output ONLY the command in a code block. So:

```
kubectl top pods -n prod
```

But the question asks to sort by memory. The default is memory. So it's correct. I'll output the command. No other text.
