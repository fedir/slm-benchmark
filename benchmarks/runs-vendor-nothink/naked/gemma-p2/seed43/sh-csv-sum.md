# gemma-p2 / sh-csv-sum / seed 43 / naked

## Prompt

The file `sales.csv` is comma-separated with a header line. Print the sum of the third column over all data rows, and nothing else. Reply with ONLY the bash command (a one-liner or pipeline) in a code block.

## Attempt 1: PASS (hidden: output matches)

- 30 tokens in 0.7s, finish: stop

```bash
tail -n +2 sales.csv | awk -F',' '{sum+=$3} END {print sum}'
```
