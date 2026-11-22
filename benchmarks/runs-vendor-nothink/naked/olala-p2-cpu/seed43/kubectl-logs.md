# olala-p2-cpu / kubectl-logs / seed 43 / naked

## Prompt

Give the single kubectl command to stream (follow) the last 100 log lines of container `app` in pod `api-0`. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 816 tokens in 10.1s, finish: stop

kubectl logs -f api-0 -c app -n <namespace>
But wait, the question didn't specify namespace. So default namespace? It says "container `app` in pod `api-0`". Without namespace, default namespace? Usually, kubectl logs -f <pod> <container>. Actually, correct syntax: `kubectl logs -f <pod> <container>`. However, if the container name is inside the pod spec, but it's named `app`. So it's: `kubectl logs -f api-0 -c app`. But without namespace? By default namespace. So: `kubectl logs -f api-0 -c app`. But to stream last 100 lines? There is `tail` option. But kubectl logs already tail? The default is tail. So: `kubectl logs -f api-0 -c app`. But can we specify -n? No, default. So correct command: `kubectl logs -f api-0 -c app`. But they want last 100 lines? Actually, kubectl logs -f will follow logs, but might be infinite? To limit, there is `--tail`? Actually, `kubectl logs` doesn't have a direct tail flag. It just streams. To limit number of lines, you can use `--tail=100`. But the question: "stream (follow) the last 100 log lines". So you need to ask kubectl to show last 100 lines while following. Using `--tail=100`? Actually, kubectl logs -f api-0 -c app --tail=100? The correct kubectl logs command? There is no built-in tail. But you can do: `kubectl logs -f api-0 -c app --tail=100`. But the question asks to provide the command. Typically, to get last 100 lines of logs for a container, you'd pipe: `kubectl logs -f api-0 -c app --tail=100`. But is that standard? Actually, kubectl logs with `--tail` parameter exists? Quick check: kubectl logs -h shows options. Options: -p, --follow, --tail=LINE. Actually yes: `kubectl logs -f --tail=100`. But the container name is not specified. So `kubectl logs -f --tail=100 api-0 -c app`. No. The syntax is: `kubectl logs [options] <pod> [container]`. Options include: -c, -f, --tail. So: `kubectl logs -f api-0 -c app --tail=100`. But that's ambiguous: default namespace? Might need namespace but default. So final command: `kubectl logs -f api-0 -c app --tail=100`. But the question says "the last 100 log lines". So `--tail=100` is the flag. So answer: `kubectl logs -f api-0 -c app --tail=100`. I think that's correct. So final code block: 

```
kubectl logs -f api-0 -c app --tail=100
```

But wait, it's to stream the last 100 lines. Should it be `--tail=100`? Yes. So I'll output that. But I must output only the command in a code block. So code block containing the exact command. 

Thus: 
```
kubectl logs -f api-0 -c app --tail=100
```

But note: if container is named 'app' and pod 'api-0', this is correct. So I will output that.
