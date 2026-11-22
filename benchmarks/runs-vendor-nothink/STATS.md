# Repeated-run statistics

- naked / gemma-mlx-terse: started 2026-11-22 19:38:46, uptime 26600 min, 13341 MB available, swap used 1815 MB, load 3.28
- naked / gemma-p1: started 2026-11-22 20:25:01, uptime 26646 min, 12600 MB available, swap used 25259 MB, load 2.86
- naked / gemma-p2: started 2026-11-22 20:40:18, uptime 26662 min, 15915 MB available, swap used 28569 MB, load 3.94
- naked / gemma-p3: started 2026-11-22 20:27:10, uptime 26648 min, 12405 MB available, swap used 25243 MB, load 4.33
- naked / olala-7a1b-q6k-terse: started 2026-11-22 19:34:59, uptime 26596 min, 13136 MB available, swap used 1847 MB, load 2.82
- naked / olala-p1: started 2026-11-22 20:07:38, uptime 26629 min, 10674 MB available, swap used 22471 MB, load 3.99
- naked / olala-p2-cpu: started 2026-11-22 21:29:40, uptime 26711 min, 14313 MB available, swap used 29773 MB, load 6.44
- naked / olala-p2-grammar: started 2026-11-22 21:48:05, uptime 26729 min, 14862 MB available, swap used 29849 MB, load 3.51
- naked / olala-p2-q8safe: started 2026-11-22 22:20:27, uptime 26762 min, 10136 MB available, swap used 29561 MB, load 2.42
- naked / olala-p2: started 2026-11-22 20:28:39, uptime 26650 min, 11387 MB available, swap used 25211 MB, load 9.37
- naked / olala-p3: started 2026-11-22 20:15:55, uptime 26637 min, 12063 MB available, swap used 24063 MB, load 5.37
- naked / ornith-mlx-terse: started 2026-11-22 19:37:16, uptime 26598 min, 11587 MB available, swap used 1815 MB, load 6.11
- naked / ornith-p1: started 2026-11-22 20:20:44, uptime 26642 min, 12668 MB available, swap used 25315 MB, load 6.63
- naked / ornith-p2: started 2026-11-22 20:37:54, uptime 26659 min, 15491 MB available, swap used 28569 MB, load 7.45
- naked / ornith-p3: started 2026-11-22 20:23:50, uptime 26645 min, 12924 MB available, swap used 25267 MB, load 2.56
- harness / olala-7a1b-q6k: started 2026-11-22 19:21:13, uptime 26582 min, 13483 MB available, swap used 2247 MB, load 3.55

## A. Stability, no harness (first attempt, one run per seed)

| Model (source) | Seeds | Score per seed | Mean ± SD | Range | Always pass | Never pass | Flaky | Best-of-runs | Speed t/s (mean ± SD of runs) |
|---|---:|---|---|---|---:|---:|---:|---:|---|
| gemma-mlx-terse (naked) | 1 | 31/40 | 31.0 | 31-31 | 31 | 9 | 0 | 31/40 | 44.3 |
| gemma-p1 (naked) | 1 | 26/40 | 26.0 | 26-26 | 26 | 14 | 0 | 26/40 | 42.2 |
| gemma-p2 (naked) | 3 | 26/40 / 28/40 / 28/40 | 27.3 ± 1.2 | 26-28 | 25 | 10 | 5 | 30/40 | 41.2 ± 0.8 |
| gemma-p3 (naked) | 1 | 27/40 | 27.0 | 27-27 | 27 | 13 | 0 | 27/40 | 42.1 |
| olala-7a1b-q6k (harness first attempt) | 1 | 6/40 | 6.0 | 6-6 | 39 | 34 | -33 | 6/40 | 82.9 |
| olala-7a1b-q6k-terse (naked) | 1 | 24/40 | 24.0 | 24-24 | 24 | 16 | 0 | 24/40 | 69.9 |
| olala-p1 (naked) | 1 | 17/40 | 17.0 | 17-17 | 17 | 23 | 0 | 17/40 | 79.3 |
| olala-p2 (naked) | 3 | 23/40 / 25/40 / 26/40 | 24.7 ± 1.5 | 23-26 | 18 | 9 | 13 | 31/40 | 76.2 ± 3.7 |
| olala-p2-cpu (naked) | 3 | 26/40 / 26/40 / 24/40 | 25.3 ± 1.2 | 24-26 | 20 | 8 | 12 | 32/40 | 52.1 ± 5.2 |
| olala-p2-grammar (naked) | 3 | 29/40 / 27/40 / 25/40 | 27.0 ± 2.0 | 25-29 | 21 | 7 | 12 | 33/40 | 52.8 ± 0.7 |
| olala-p2-q8safe (naked) | 3 | 21/40 / 26/40 / 23/40 | 23.3 ± 2.5 | 21-26 | 16 | 11 | 13 | 29/40 | 68.6 ± 1.1 |
| olala-p3 (naked) | 1 | 19/40 | 19.0 | 19-19 | 19 | 21 | 0 | 19/40 | 76.7 |
| ornith-mlx-terse (naked) | 1 | 26/40 | 26.0 | 26-26 | 26 | 14 | 0 | 26/40 | 32.9 |
| ornith-p1 (naked) | 1 | 26/40 | 26.0 | 26-26 | 26 | 14 | 0 | 26/40 | 31.8 |
| ornith-p2 (naked) | 3 | 28/40 / 25/40 / 26/40 | 26.3 ± 1.5 | 25-28 | 20 | 7 | 13 | 33/40 | 31.2 ± 0.4 |
| ornith-p3 (naked) | 1 | 33/40 | 33.0 | 33-33 | 33 | 7 | 0 | 33/40 | 33.4 |

Per category (mean pass count over seeds, out of the category size):

| Model | kubectl (10) | python (12) | regex (8) | shell (5) | sql (5) |
|---|---:|---:|---:|---:|---:|
| gemma-mlx-terse | 7.0 | 9.0 | 7.0 | 4.0 | 4.0 |
| gemma-p1 | 7.0 | 7.0 | 7.0 | 1.0 | 4.0 |
| gemma-p2 | 7.3 ± 0.6 | 7.3 ± 0.6 | 7.3 ± 1.2 | 1.3 ± 0.6 | 4.0 ± 0.0 |
| gemma-p3 | 7.0 | 8.0 | 7.0 | 1.0 | 4.0 |
| olala-7a1b-q6k | 0.0 | 4.0 | 2.0 | 0.0 | 0.0 |
| olala-7a1b-q6k-terse | 6.0 | 11.0 | 3.0 | 0.0 | 4.0 |
| olala-p1 | 8.0 | 4.0 | 0.0 | 1.0 | 4.0 |
| olala-p2 | 6.7 ± 1.2 | 10.0 ± 1.0 | 2.0 ± 0.0 | 1.3 ± 0.6 | 4.7 ± 0.6 |
| olala-p2-cpu | 7.3 ± 0.6 | 10.0 ± 1.0 | 2.3 ± 1.5 | 1.3 ± 0.6 | 4.3 ± 0.6 |
| olala-p2-grammar | 6.0 ± 1.0 | 9.3 ± 1.5 | 5.0 ± 1.0 | 1.7 ± 0.6 | 5.0 ± 0.0 |
| olala-p2-q8safe | 7.0 ± 1.0 | 8.7 ± 1.2 | 1.7 ± 1.5 | 1.3 ± 0.6 | 4.7 ± 0.6 |
| olala-p3 | 9.0 | 5.0 | 1.0 | 1.0 | 3.0 |
| ornith-mlx-terse | 7.0 | 8.0 | 3.0 | 4.0 | 4.0 |
| ornith-p1 | 8.0 | 5.0 | 5.0 | 4.0 | 4.0 |
| ornith-p2 | 8.3 ± 0.6 | 5.3 ± 0.6 | 5.0 ± 1.0 | 3.3 ± 0.6 | 4.3 ± 0.6 |
| ornith-p3 | 8.0 | 9.0 | 7.0 | 4.0 | 5.0 |

### Per question: passes / runs (`*` = flaky, i.e. the model gave different outcomes across seeds)

| Question | gemma-mlx-terse | gemma-p1 | gemma-p2 | gemma-p3 | olala-7a1b-q6k | olala-7a1b-q6k-terse | olala-p1 | olala-p2 | olala-p2-cpu | olala-p2-grammar | olala-p2-q8safe | olala-p3 | ornith-mlx-terse | ornith-p1 | ornith-p2 | ornith-p3 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| regex-ipv4 | 0/1 | 1/1 | 2/3* | 1/1 | 1/1 | 1/1 | 0/1 | 0/3 | 1/3* | 3/3 | 0/3 | 0/1 | 0/1 | 1/1 | 3/3 | 1/1 |
| regex-date | 1/1 | 1/1 | 3/3 | 1/1 | 0/1 | 1/1 | 0/1 | 0/3 | 0/3 | 2/3* | 0/3 | 0/1 | 0/1 | 0/1 | 2/3* | 1/1 |
| regex-hexcolor | 1/1 | 1/1 | 3/3 | 1/1 | 1/1 | 0/1 | 0/1 | 0/3 | 2/3* | 3/3 | 2/3* | 0/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| py-intervals | 1/1 | 0/1 | 0/3 | 0/1 | 1/1 | 1/1 | 0/1 | 2/3* | 3/3 | 3/3 | 2/3* | 0/1 | 0/1 | 0/1 | 1/3* | 1/1 |
| py-lis | 1/1 | 0/1 | 0/3 | 0/1 | 1/1 | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 1/1 | 1/1 | 1/3* | 1/1 |
| py-topk | 1/1 | 1/1 | 3/3 | 1/1 | 1/1 | 1/1 | 1/1 | 2/3* | 2/3* | 1/3* | 0/3 | 1/1 | 1/1 | 0/1 | 1/3* | 1/1 |
| py-coins | 1/1 | 1/1 | 3/3 | 1/1 | 1/1 | 1/1 | 0/1 | 3/3 | 3/3 | 3/3 | 3/3 | 0/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| kubectl-pods-sorted | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 2/3* | 2/3* | 0/3 | 2/3* | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| kubectl-scale | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| kubectl-logs | 0/1 | 0/1 | 0/3 | 0/1 | - | 0/1 | 0/1 | 2/3* | 1/3* | 1/3* | 0/3 | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| kubectl-nodes-names | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 0/1 | 1/1 | 3/3 | 1/1 |
| regex-time24 | 1/1 | 1/1 | 3/3 | 0/1 | - | 0/1 | 0/1 | 1/3* | 1/3* | 2/3* | 0/3 | 0/1 | 0/1 | 0/1 | 2/3* | 1/1 |
| regex-semver | 1/1 | 0/1 | 2/3* | 1/1 | - | 0/1 | 0/1 | 0/3 | 2/3* | 0/3 | 2/3* | 0/1 | 0/1 | 0/1 | 0/3 | 1/1 |
| regex-mac | 1/1 | 1/1 | 3/3 | 1/1 | - | 0/1 | 0/1 | 3/3 | 0/3 | 0/3 | 0/3 | 0/1 | 0/1 | 1/1 | 0/3 | 1/1 |
| regex-uuid | 1/1 | 1/1 | 3/3 | 1/1 | - | 0/1 | 0/1 | 1/3* | 1/3* | 2/3* | 0/3 | 1/1 | 1/1 | 1/1 | 2/3* | 0/1 |
| regex-slug | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 0/1 | 1/3* | 0/3 | 3/3 | 1/3* | 0/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| py-parens | 0/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 0/1 | 2/3* | 1/3* | 3/3 | 2/3* | 0/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| py-roman | 0/1 | 0/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 0/1 | 1/1 | 0/1 | 3/3 | 1/1 |
| py-rle | 1/1 | 1/1 | 1/3* | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 0/1 | 1/1 | 0/3 | 0/1 |
| py-flatten | 0/1 | 0/1 | 0/3 | 0/1 | - | 0/1 | 0/1 | 1/3* | 0/3 | 0/3 | 0/3 | 0/1 | 1/1 | 0/1 | 0/3 | 0/1 |
| py-twosum | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 0/1 | 3/3 | 3/3 | 3/3 | 3/3 | 0/1 | 0/1 | 1/1 | 2/3* | 1/1 |
| py-editdist | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 0/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 0/1 | 0/1 | 0/3 | 0/1 |
| py-spiral | 1/1 | 0/1 | 0/3 | 0/1 | - | 1/1 | 0/1 | 2/3* | 3/3 | 2/3* | 2/3* | 0/1 | 1/1 | 0/1 | 1/3* | 1/1 |
| py-sieve | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 0/1 | 3/3 | 3/3 | 1/3* | 2/3* | 1/1 | 1/1 | 0/1 | 1/3* | 1/1 |
| kubectl-label-selector | 1/1 | 1/1 | 3/3 | 1/1 | - | 0/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| kubectl-rollout-restart | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| kubectl-exec | 1/1 | 0/1 | 1/3* | 0/1 | - | 0/1 | 0/1 | 0/3 | 0/3 | 1/3* | 1/3* | 0/1 | 0/1 | 0/1 | 1/3* | 0/1 |
| kubectl-portforward | 0/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 2/3* | 3/3 | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| kubectl-events-sorted | 0/1 | 0/1 | 0/3 | 0/1 | - | 0/1 | 1/1 | 0/3 | 1/3* | 0/3 | 2/3* | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| kubectl-top | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 1/3* | 3/3 | 2/3* | 1/3* | 1/1 | 0/1 | 0/1 | 0/3 | 0/1 |
| sql-top-earners | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| sql-dept-stats | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 2/3* | 1/1 | 1/1 | 1/1 | 2/3* | 1/1 |
| sql-no-orders | 1/1 | 1/1 | 3/3 | 1/1 | - | 1/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 0/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| sql-second-salary | 0/1 | 0/1 | 0/3 | 0/1 | - | 1/1 | 0/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 0/1 | 1/1 | 2/3* | 1/1 |
| sql-monthly | 1/1 | 1/1 | 3/3 | 1/1 | - | 0/1 | 1/1 | 2/3* | 1/3* | 3/3 | 3/3 | 0/1 | 1/1 | 0/1 | 3/3 | 1/1 |
| sh-count-errors | 0/1 | 0/1 | 0/3 | 0/1 | - | 0/1 | 0/1 | 0/3 | 0/3 | 0/3 | 0/3 | 0/1 | 0/1 | 0/1 | 0/3 | 0/1 |
| sh-top-ips | 1/1 | 0/1 | 0/3 | 0/1 | - | 0/1 | 0/1 | 0/3 | 0/3 | 1/3* | 0/3 | 0/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| sh-csv-sum | 1/1 | 1/1 | 3/3 | 1/1 | - | 0/1 | 1/1 | 3/3 | 3/3 | 3/3 | 3/3 | 1/1 | 1/1 | 1/1 | 3/3 | 1/1 |
| sh-rename-ext | 1/1 | 0/1 | 0/3 | 0/1 | - | 0/1 | 0/1 | 0/3 | 0/3 | 0/3 | 0/3 | 0/1 | 1/1 | 1/1 | 1/3* | 1/1 |
| sh-distinct-words | 1/1 | 0/1 | 1/3* | 0/1 | - | 0/1 | 0/1 | 1/3* | 1/3* | 1/3* | 1/3* | 0/1 | 1/1 | 1/1 | 3/3 | 1/1 |

## B. Harness: generate -> verify (public examples / offline kubectl parser) -> retry with feedback

Score = hidden-test passes out of 40, per seed, then mean ± SD over seeds.

| Model | No harness | +1 retry | +2 retries | Answers rejected by verifier per run | Fixed by retry | Broken by retry | Verifier OK but hidden test failed | Time cost |
|---|---|---|---|---|---:|---:|---:|---|
| olala-7a1b-q6k | 6.0 (6) | 7.0 (7) | 7.0 (7) | 1.0 | 1 | 0 | 0 | x1.07 |

### Per question: passes without harness -> +1 retry -> +2 retries (over the same seeds)

| Question | olala-7a1b-q6k |
|---|---|
| regex-ipv4 | 1/1 -> 1/1 -> 1/1 |
| regex-date | 0/1 -> 1/1 -> 1/1 |
| regex-hexcolor | 1/1 -> 1/1 -> 1/1 |
| py-intervals | 1/1 -> 1/1 -> 1/1 |
| py-lis | 1/1 -> 1/1 -> 1/1 |
| py-topk | 1/1 -> 1/1 -> 1/1 |
| py-coins | 1/1 -> 1/1 -> 1/1 |
| kubectl-pods-sorted | - |
| kubectl-scale | - |
| kubectl-logs | - |
| kubectl-nodes-names | - |
| regex-time24 | - |
| regex-semver | - |
| regex-mac | - |
| regex-uuid | - |
| regex-slug | - |
| py-parens | - |
| py-roman | - |
| py-rle | - |
| py-flatten | - |
| py-twosum | - |
| py-editdist | - |
| py-spiral | - |
| py-sieve | - |
| kubectl-label-selector | - |
| kubectl-rollout-restart | - |
| kubectl-exec | - |
| kubectl-portforward | - |
| kubectl-events-sorted | - |
| kubectl-top | - |
| sql-top-earners | - |
| sql-dept-stats | - |
| sql-no-orders | - |
| sql-second-salary | - |
| sql-monthly | - |
| sh-count-errors | - |
| sh-top-ips | - |
| sh-csv-sum | - |
| sh-rename-ext | - |
| sh-distinct-words | - |

## C. Retry behaviour

| Model | Retries issued | Retry returned the same code block unchanged | Retries that passed the hidden tests | Mean tokens: first attempt / retry | Attempts that hit the token cap | Longest attempt (tokens) |
|---|---:|---:|---:|---|---:|---:|
| olala-7a1b-q6k | 1 | 0 | 1 | 711 / 119 | 2 | 2048 |

## D. Reproducibility of section 5 (seed 42 here vs the single run in REPORT.md section 5)

| Model | Same pass/fail outcome | Differing questions |
|---|---:|---|
