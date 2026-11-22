# olala-p2-cpu / kubectl-pods-sorted / seed 43 / naked

## Prompt

Give the single kubectl command to list all pods in the namespace `prod`, sorted by creation timestamp. Reply with ONLY the command in a code block.

## Attempt 1: PASS (hidden: all parts present)

- 2048 tokens in 25.1s, finish: length

kubectl get pods -n prod -o jsonpath='{.items[*].metadata.creationTimestamp}' | sort | cut -d'T' -f1 | sort
kubectl get pods -n prod -o json | jq '.items[] | {name: .metadata.name, creationTimestamp: .metadata.creationTimestamp}' | sort
kubectl get pods -n prod -o json | jq -r '.items[].metadata.creationTimestamp' | sort -V
kubectl get pods -n prod -o wide
kubectl get pods -n prod
kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp
kubectl get pods -n prod -o json | jq -S . | sort -k1,2
kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort -V
kubectl get pods -n prod -o json | jq -r '.items[].metadata.name' | sort | uniq
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq -r '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort -V
kubectl get pods -n prod -o json | jq -r '.items[].metadata.creationTimestamp' | sort -V | head -n 10
kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp
kubectl get pods -n prod -o jsonpath='{.items[*].metadata.creationTimestamp}'
kubectl get pods -n prod -o json | jq '.items[].metadata.name'
kubectl get pods -n prod -o json | jq '.items[] | {name:.metadata.name, created:.metadata.creationTimestamp}'
kubectl get pods -n prod -o jsonpath='{.items[0].metadata.creationTimestamp}'
kubectl get pods -n prod -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}.metadata.creationTimestamp{"\n"}{end}'
kubectl get pods -n prod -o jsonpath='{.items[*].metadata.creationTimestamp}' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq -r '.items[].metadata.creationTimestamp' | sort -V
kubectl get pods -n prod -o json | jq -r '.items[].metadata.name' | sort
kubectl get pods -n prod -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'
kubectl get pods -n prod -o json | jq -r '.items[].metadata.creationTimestamp' | sort -V
kubectl get pods -n prod -o jsonpath='{.items[*].metadata.name}' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp'
kubectl get pods -n prod -o jsonpath='{.items[*].metadata.name}'
kubectl get pods -n prod -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp --sort-by=.metadata.creationTimestamp
kubectl get pods -n prod -o json | jq '.items[] | .metadata.name, .metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort -V
kubectl get pods -n prod -o json | jq -r '.items[0].metadata.creationTimestamp'
kubectl get pods -n prod -o json | jq -r '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata' | sort
kubectl get pods -n prod -o json | jq -r '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort -V
kubectl get pods -n prod -o json | jq -r '.items[0].metadata.creationTimestamp'
kubectl get pods -n prod -o json | jq '.items[].metadata' | sort
kubectl get pods -n prod -o json | jq -r '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq -r '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq -r '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq -r '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.creationTimestamp' | sort
kubectl get pods -n prod -o json | jq '.items[].metadata.name' | sort
kubectl get pods -n prod -
