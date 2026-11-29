# Ternary-Bonsai 2.5 27B tops our local benchmark, once you force its thinking off

*Observations from a small local benchmark on one Mac, 29 November 2026. Three seeds, 40 tasks. The Gemma, Ornith and Olala
rows come from our earlier runs (22 November, see [the Olala article](benchmarking_olala.md)); the two Bonsai rows are new.
Treat the numbers as indications, not a ranking.*

## TL;DR

- **Ternary-Bonsai-2.5-27B** (PrismML, 2-bit MLX, 8.6 GB) scored **36.7 ± 0.6 out of 40** on our suite with thinking off:
  about 9 tasks above the next model (Gemma 4 E4B, 27.3 ± 1.2). Its three seeds were 37, 37 and 36.
- Its 9B sibling, **Ternary-Bonsai-2 9B** (3.5 GB), came last: **23.3 ± 0.6**. Same family, same 2-bit trick, 13 tasks apart.
- The price of the 27B is speed: about **15 tokens per second** end to end, against 34 to 66 for the other models.
- **Disabling thinking is the hard part.** In LM Studio, every request-level switch we tried was ignored by both Bonsai
  models. What works is writing the prompt yourself, ending with an empty closed `<think>` block, and sending it to
  `/v1/completions`.

## 1. Setup

| | |
|---|---|
| Machine | Apple M4 Pro, 24 GB unified memory, macOS |
| Suite | 40 tasks: 12 Python, 10 kubectl, 8 regex, 5 SQL, 5 shell. Graded by hidden tests, not by eye |
| Protocol | Single shot, no retries, thinking off, seeds 42, 43, 44, `max_tokens` 2048, one shared system prompt |
| System prompt | "Reply with exactly one code block and nothing else. Shortest correct code. No prose, comments, docstrings, type hints, tests or examples." |
| Bonsai 2.5 27B | `Ternary-Bonsai-2.5-27B-mlx-2bit`, 8.6 GB, in LM Studio |
| Bonsai 2 9B | `Ternary-Bonsai-2-9B-mlx-2bit`, 3.5 GB, in LM Studio |
| Gemma 4 E4B, Ornith 1.5 9B | MLX 4-bit builds, in LM Studio |
| Olala 7A1B | `q6_k` GGUF (6.3 GB) on OVH's llama.cpp fork, Metal, with a grammar (section 4) |

Sampling is each model's own recommendation, so it is not identical across rows:

| Model | Temperature | top_p | top_k | Other |
|---|---|---|---|---|
| Bonsai 2 and 2.5 | 0.7 | 0.8 | 20 | min_p 0, presence penalty 1.5, penalty window 64 (PrismML's non-thinking profile) |
| Gemma, Ornith | 0.6 | 0.95 | 20 | |
| Olala | 0.8 | 0.9 | 40 | |

## 2. Results

Mean ± SD over three seeds:

| Model | Total /40 | regex /8 | python /12 | kubectl /10 | sql /5 | shell /5 | Mean tokens | Tokens/s | s/seed |
|---|---|---|---|---|---|---|---|---|---|
| **Bonsai 2.5 27B** (MLX 2-bit) | **36.7 ± 0.6** | 8.0 ± 0.0 | 11.0 ± 0.0 | 8.3 ± 0.6 | 5.0 ± 0.0 | 4.3 ± 0.6 | 56 | 14.9 | 151 |
| Gemma 4 E4B (MLX 4-bit) | 27.3 ± 1.2 | 7.3 ± 1.2 | 7.3 ± 0.6 | 7.3 ± 0.6 | 4.0 ± 0.0 | 1.3 ± 0.6 | 58 | 42.8 | 54 |
| Olala 7A1B q6_k, grammar | 27.0 ± 2.0 | 5.0 ± 1.0 | 9.3 ± 1.5 | 6.0 ± 1.0 | 5.0 ± 0.0 | 1.7 ± 0.6 | 67 | 65.8 | 41 |
| Ornith 1.5 9B (MLX 4-bit) | 26.3 ± 1.5 | 5.0 ± 1.0 | 5.3 ± 0.6 | 8.3 ± 0.6 | 4.3 ± 0.6 | 3.3 ± 0.6 | 58 | 34.3 | 68 |
| **Bonsai 2 9B** (MLX 2-bit) | **23.3 ± 0.6** | 3.0 ± 0.0 | 7.7 ± 1.2 | 5.7 ± 0.6 | 4.3 ± 0.6 | 2.7 ± 0.6 | 54 | 44.5 | 49 |

No model hit the token limit in any of its 120 attempts, except Olala with the grammar (1 of 120).

**Tokens/s** is the total number of generated tokens divided by the total wall-clock time of the requests (120 attempts per
row). It is an end-to-end figure: it includes prompt processing and server overhead, and the answers are short (about 55 to
70 tokens), so it understates the pure decoding speed. Use it to compare models in this setup, not as a hardware benchmark.
Olala runs on a different engine (llama.cpp) from the others (LM Studio's MLX), so its figure is not comparable with theirs.

What we read from it:

- **The 27B gap is real.** Its three seeds sit within one task of each other, and the gap to the next model is about 9
  tasks, many times the seed spread. The other four models are within about 4 tasks of each other, and their spreads
  overlap.
- **It is strong where the others were weak.** Regex 8.0/8 (the others 2 to 7.3), SQL 5.0/5, Python 11.0/12 and shell
  4.3/5 (the others 1.3 to 3.3). It matches the best kubectl score (8.3).
- **Only two tasks fail in every seed:** `kubectl-top` and `py-flatten`. Two more fail in some seeds
  (`kubectl-events-sorted`, `sh-count-errors`). In seed 42 the failures were a missing `--sort-by=memory`, a missing
  `--sort-by=...lastTimestamp`, and a `RecursionError` in `py-flatten`. They look like real model mistakes, not grader quirks.
- **Size matters a lot within one family.** Bonsai 2 9B is the lowest-scoring model of the five, while Bonsai 2.5 27B is the
  highest. We changed size and version together, so we cannot say how much each contributes.
- **The 27B is the slowest:** about 3 times the time per seed of its 9B sibling (151 s against 49 s) and 8.6 GB of weights
  against 3.5 GB. Whether the quality is worth it depends on what you are doing.
- **Output is clean:** 0 `<think>` tags in the 120 answers of each Bonsai model, and about 55 tokens per answer.

## 3. The blocker: turning Bonsai's thinking off in LM Studio

With default settings, Bonsai reasons. On six short tasks, **all six** ran to a 1500-token limit with reasoning in
`reasoning_content` and no answer, and it took 157 s for six tasks. Thinking has to be off for a fair comparison with the other models.

The chat template of both models has a switch: with `enable_thinking: false` the prompt ends with an empty
`<think>\n\n</think>\n\n`, and the model starts straight on its answer. PrismML's documentation says to use
`chat_template_kwargs.enable_thinking=false` on llama-server, and a top-level `enable_thinking=false` on their own MLX server.

**LM Studio ignored all of it.** We sent each form to the model through LM Studio's API:

| Request field | Bonsai 2 9B | Bonsai 2.5 27B |
|---|---|---|
| No switch (default) | reasons, hits limit (6 of 6 tasks) | reasons, hits limit (1 task) |
| `chat_template_kwargs: {enable_thinking: false}` | still reasons (6 of 6 tasks) | still reasons (1 task) |
| top-level `enable_thinking: false` (+ PrismML's sampling profile) | still reasons (1 task) | still reasons (1 task) |
| `reasoning_effort: "none"` | still reasons (6 of 6 tasks) | not tried: the template allows only `xhigh`, `medium`, `low` |
| `thinking_budget_tokens: 0` (top level, and inside the template kwargs) | still reasons (6 of 6 tasks) | not tried |

The single-task rows are one request each with a 400-token cap, so they are a quick check and not a measurement. We also did
not try the `medium` or `low` effort levels on the 27B, which cut thinking short but do not turn it off.

**What works: write the prompt yourself.** Skip the server's template handling and send the already-rendered ChatML prompt
to `/v1/completions`, ending with the empty, closed think block:

```
<|im_start|>system
{system prompt}<|im_end|>
<|im_start|>user
{task}<|im_end|>
<|im_start|>assistant
<think>

</think>

```

On a test request, Bonsai 2 answered in 47 tokens in 1 second and stopped by itself, and Bonsai 2.5 did the same in 3 seconds.
Across the full runs, no answer contained a `<think>` tag and no attempt ran to the limit. For Bonsai 2 we confirmed the
prompt against the template by reading the template. For the 2.5, we read the template too (with thinking off it adds no
extra system text) but did not render it, so the match is by inspection.

This is the same lesson as our Olala and Gemma runs: "disable reasoning" is a per-model, per-runtime setting, and a request
field that the server silently ignores looks exactly like one that works until you count the tokens.

## 4. How the other rows were run

- **Gemma 4 E4B:** LM Studio ignores `enable_thinking: false` for Gemma as well; `reasoning_effort: "none"` is what turned
  its thinking off (reasoning on 0 of 120 attempts).
- **Ornith 1.5 9B:** `chat_template_kwargs: {enable_thinking: false}` works in LM Studio.
- **Olala 7A1B:** with thinking off, plain Olala often fails to end its answer (15 of 120 attempts ran to the limit, 626
  tokens on average, 24.7 ± 1.5 out of 40). The Olala row here uses a grammar that allows exactly one fenced code block, sent
  to the raw `/completion` endpoint of the OVH llama.cpp fork. It is a different decoding setup from the other rows. The
  details, the checks that ruled out Metal and the quantization, and our report to OVH (discussion #4 on the GGUF repository)
  are in [the Olala article](benchmarking_olala.md).

## 5. Caveats

- **Not like-for-like.** The models differ in size (from about 1B active parameters to 27B), in quantization (2-bit, 4-bit,
  GGUF q6_k), in engine and in sampling. A 27B model against models of 9B and under is not a fair fight, and we did not
  test a larger model from the other families.
- **Sampling penalties may not have applied.** We sent PrismML's presence-penalty settings (1.5, window 64) in the request,
  but we do not know whether LM Studio honours them. If it does not, the Bonsai rows ran with plain temperature, top_p and top_k.
- **Possible contamination.** The tasks are standard kinds (regex, classic Python problems, kubectl, SQL). A very high score
  could partly reflect training data, and we cannot rule that out.
- **Small sample.** Three seeds and 40 tasks. Differences under about two tasks are noise.
- **Tokens/s is end to end** and short answers understate decoding speed (section 2). Olala's figure uses a different engine.
- **Shell tasks were graded with macOS (BSD) tools** inside `sandbox-exec`, not GNU tools as in earlier Linux runs. Shell
  scores may be a little off.
- **Prompt and thinking switch:** one shared system prompt (p2) was chosen on our earlier tests, a judgement call.

## 6. Reproducing it

Results are in `benchmarks/runs-vendor-nothink/naked/<run>/seed<N>/`, one JSON and one Markdown file per task. The runs here
are `bonsai25-p2` (Bonsai 2.5 27B), `bonsai-p2` (Bonsai 2 9B), `gemma-p2`, `ornith-p2` and `olala-p2-grammar`. The model
entries are in `benchmarks/models.json`. The Bonsai entries use a `rawprompt` setting: the harness builds the ChatML prompt,
appends the empty closed think block and calls `/v1/completions` on LM Studio (port 1234). For example:

```
python3 benchmarks/repeat.py --mode naked -m bonsai25-p2 --seeds 42,43,44 --sampling vendor-nothink
```

LM Studio must be running with its server enabled. The harness unloads other models and loads the one it needs.

## 7. Takeaways

1. **Check the token counts, not only the pass rate.** A model that ignores your thinking switch burns its whole budget
   (1500 tokens per answer for Bonsai, against about 56 once thinking was really off) and may never reach an answer.
2. **Don't trust a request field because it is documented.** The same field is honoured by one server and ignored by another.
   When it matters, build the prompt yourself.
3. **Size still wins.** In this suite, a 27B model at 2-bit beat the 4-bit and 6-bit models of roughly 1B-active to 9B size
   by a wide margin, at roughly a third of their speed (different engines, so indicative only).
4. **Quantization to 2 bits is usable.** Both Bonsai models answered cleanly and stopped on their own. We did not test their
   accuracy against a higher-precision build, so we cannot say how much the 2-bit format costs.
