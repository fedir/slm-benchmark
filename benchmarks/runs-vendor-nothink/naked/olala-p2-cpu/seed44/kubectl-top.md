# olala-p2-cpu / kubectl-top / seed 44 / naked

## Prompt

Give the single kubectl command to show the CPU and memory usage of the pods in namespace `prod`, sorted by memory. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 329 tokens in 5.2s, finish: stop

kubectl top pods -n prod --sort-by=memory

Wait, but the user asked to show CPU and memory usage sorted by memory. The kubectl command to show CPU and memory usage per pod? The 'kubectl top pods' does show CPU and memory. However the sort-by=memory sorts pods by memory usage, but by default 'kubectl top pods' returns only CPU and memory usage per pod. It's the most direct command. However 'kubectl top pods -n prod' without sorting, and then sort. The user wants sorted by memory. So 'kubectl top pods -n prod --sort-by=memory' does sort by memory. That's correct. So answer is that command. However, sometimes kubectl top pods uses memory usage. So that's correct. So I'll put that. 

But the user said "Show the CPU and memory usage of the pods in namespace `prod`, sorted by memory." The 'kubectl top' command is exactly for that. So the command is: 'kubectl top pods -n prod --sort-by=memory'. 

So the code block should be that command. However note that 'kubectl top' might not show per pod CPU? Let's check. Actually kubectl top shows CPU, memory, etc. So yes. So final answer: 

kubectl top pods -n prod --sort-by=memory

Now, but the user wants the command to show CPU and memory usage. I think that's correct.

Thus, I'll output that in a code block.
