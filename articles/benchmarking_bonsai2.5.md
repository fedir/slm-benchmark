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
- **The 27B ships an optional MTP head (speculative decoding) that LM Studio does not use.** With PrismML's own loader it
  generated about **30% faster** with identical output at greedy decoding, and about **31 tokens per second** over a full
  benchmark run at 95% draft acceptance. One draft token per round was as good as three, and better on short answers.
  Details and how to enable it are in section 4.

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
| Olala 7A1B | `q6_k` GGUF (6.3 GB) on OVH's llama.cpp fork, Metal, with a grammar (section 5) |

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

## 4. Making the 27B faster: the MTP head

The 27B pack ships an optional **multi-token prediction (MTP) head**, a 0.27 GB file (`mtp/mtp-v2-head.safetensors`). It is a
small drafter: each round it proposes a few tokens, the main model checks them in one pass, and every proposal that matches
what the main model would have produced is kept. It changes speed, not the answer.

**None of the numbers in sections 2 and 3 used it.** LM Studio loads only the 8.6 GB weights file. Its server log shows
`total_draft_tokens_count: 0` for all 121 requests we sent to the 27B, and the head is not part of the model listing. PrismML's
README says the head is switched on through their Python loader, not through a setting.

### How to enable it

1. Make a separate virtual environment and install the exact versions the pack pins (they are in `runtime/requirements.txt`
   inside the model folder: `mlx 0.32.0`, `mlx-lm 0.31.3`, `mlx-vlm 0.6.3`, `transformers 5.5.0`).
2. Use the loader shipped in the pack's `runtime/` folder, load the head, and pass it to `generate`:

```python
import sys
from pathlib import Path
PACK = Path("~/.lmstudio/models/prism-ml/Ternary-Bonsai-2.5-27B-mlx-2bit").expanduser()
sys.path.insert(0, str(PACK / "runtime"))
from mlx_vlm import generate
from mlx_vlm.prompt_utils import apply_chat_template
from mtp_artifact import load_mtp_head
from vision_artifact import chat_config, load_vl_model

model, processor, config = load_vl_model(PACK)
draft = load_mtp_head(model, PACK / "mtp/mtp-v2-head.safetensors")
prompt = apply_chat_template(processor, chat_config(config), "your question", num_images=0, enable_thinking=False)
result = generate(model, processor, prompt, max_tokens=200, temperature=0, verbose=False,
                  draft_model=draft, draft_kind="mtp", draft_block_size=2)
```

`draft_block_size=2` means **one draft token per round**, and 4 means three. We confirmed this by counting: at block 2 the engine
drafted exactly one token per round, at block 4 exactly three. In this route `enable_thinking=False` is honoured, because the
prompt is rendered by the model's own template (it ends with `<think>\n\n</think>\n\n`, identical to our hand-built prompt).

The loader code comes from the model pack and we did not audit it line by line. It also needs about 10 GB of memory (peak
9.7 GB with MTP against 9.5 GB without).

### What it gives: single queries, greedy decoding

Nine queries (three code, six kubectl), greedy, thinking off, two repetitions each after a warm-up. The engine's acceptance step
was wrapped at run time to count drafted and accepted tokens (no file was edited). Speeds are pure generation tokens per second:

| Answers | Mode | Mean tok/s | Speed-up | Draft acceptance |
|---|---|---|---|---|
| Code (`top_k_frequent`, IPv4 regex, SQL; 29 to 82 tokens) | plain | 25.7 | 1.00x | none |
| | depth 1 (block 2) | 33.0 | 1.29x | 93% (81 of 87) |
| | depth 2 (block 3) | 33.7 | 1.31x | 87% (108 of 124) |
| | depth 3 (block 4) | 33.8 | 1.32x | 76% (117 of 153) |
| kubectl (six commands; 16 to 22 tokens) | plain | 26.4 | 1.00x | none |
| | depth 1 (block 2) | 32.5 | 1.23x | 84% (52 of 62) |
| | depth 2 (block 3) | 30.2 | 1.14x | 72% (71 of 98) |
| | depth 3 (block 4) | 26.9 | 1.02x | 61% (81 of 132) |

- **MTP works:** about +30% generation speed on code answers and +23% on kubectl with one draft token.
- **Output is unchanged.** Every mode gave exactly the same text as plain at greedy decoding (36 of 36 comparisons), and the
  benchmark grades were identical.
- **Deeper is not better.** Acceptance falls with depth (93%, 87%, 76% on code; 84%, 72%, 61% on kubectl). On code answers the
  three depths are within noise of each other. On short kubectl commands, depth 3 gives almost no speed-up and was slower than
  plain on 3 of the 6 commands, because the drafter runs once per drafted token and rejected tokens are thrown away.
  Depth 1 was faster than plain on all six.

These are short queries and two repetitions each, so differences of 1 to 3 tokens per second between depths are within noise.

### What it gives: the full benchmark, depth 1

We then ran the whole suite (40 tasks, seeds 42, 43, 44) with MTP at depth 1 through the same loader, with the benchmark's
sampling (temperature 0.7, top-p 0.8, top-k 20, presence penalty 1.5):

| Run | Total /40 | regex /8 | python /12 | kubectl /10 | sql /5 | shell /5 | Mean tokens | Limit hits |
|---|---|---|---|---|---|---|---|---|
| Bonsai 2.5 27B, MTP depth 1, PrismML loader | 38.0 ± 1.0 (37, 39, 38) | 8.0 | 11.7 ± 0.6 | 8.7 ± 0.6 | 5.0 | 4.7 ± 0.6 | 54 | 0/120 |
| Bonsai 2.5 27B, LM Studio, no MTP (section 2) | 36.7 ± 0.6 (37, 37, 36) | 8.0 | 11.0 | 8.3 ± 0.6 | 5.0 | 4.3 ± 0.6 | 56 | 0/120 |

- **Draft acceptance under sampling stayed high:** 95.3% (3,140 of 3,295 drafted tokens over 120 requests), about 1.97 tokens per
  round. Sampling at temperature 0.7 did not hurt it.
- **Speed over the run:** median 31.7 generation tokens per second per request (mean 31.4), in line with the single-query
  test. End to end, including prompt processing, the run averaged 20.5 tokens per second against 14.9 for the LM Studio run.
  **That comparison mixes two engines**, so we do not credit the whole difference to MTP. The clean MTP effect is the +23% to
  +32% from the greedy single-query tests, where only the draft head changes.
- **The score difference (38.0 against 36.7) is not an MTP effect we can claim.** MTP is not supposed to change the answer
  distribution, but this run also used a different engine and random-number stream. The totals are within about 1.5 seed
  spreads, and pass/fail differed on 4 of 120 attempts (`kubectl-events-sorted`, `py-flatten`, `sh-count-errors`). We read it
  as "MTP did not hurt accuracy", nothing more.
- **Missing control:** we did not complete a plain run on the PrismML loader with the benchmark sampling (we stopped it part
  way), so there is no like-for-like speed comparison at temperature 0.7.

## 5. How the other rows were run

- **Gemma 4 E4B:** LM Studio ignores `enable_thinking: false` for Gemma as well; `reasoning_effort: "none"` is what turned
  its thinking off (reasoning on 0 of 120 attempts).
- **Ornith 1.5 9B:** `chat_template_kwargs: {enable_thinking: false}` works in LM Studio.
- **Olala 7A1B:** with thinking off, plain Olala often fails to end its answer (15 of 120 attempts ran to the limit, 626
  tokens on average, 24.7 ± 1.5 out of 40). The Olala row here uses a grammar that allows exactly one fenced code block, sent
  to the raw `/completion` endpoint of the OVH llama.cpp fork. It is a different decoding setup from the other rows. The
  details, the checks that ruled out Metal and the quantization, and our report to OVH (discussion #4 on the GGUF repository)
  are in [the Olala article](benchmarking_olala.md).

## 6. Caveats

- **Not like-for-like.** The models differ in size (from about 1B active parameters to 27B), in quantization (2-bit, 4-bit,
  GGUF q6_k), in engine and in sampling. A 27B model against models of 9B and under is not a fair fight, and we did not
  test a larger model from the other families.
- **Sampling penalties may not have applied.** We sent PrismML's presence-penalty settings (1.5, window 64) in the request,
  but we do not know whether LM Studio honours them. If it does not, the Bonsai rows ran with plain temperature, top_p and top_k.
- **Possible contamination.** The tasks are standard kinds (regex, classic Python problems, kubectl, SQL). A very high score
  could partly reflect training data, and we cannot rule that out.
- **Small sample.** Three seeds and 40 tasks. Differences under about two tasks are noise.
- **Tokens/s is end to end** and short answers understate decoding speed (section 2). Olala's figure uses a different engine.
- **The headline 27B numbers (sections 2 and 3) are without MTP**, through LM Studio. The MTP results (section 4) come from a
  different engine, a small sample of single queries at greedy decoding, and one full run without a same-engine plain control.
  The MTP depth recommendation is based on nine short queries and has not been tested under sampling beyond depth 1.
- **Shell tasks were graded with macOS (BSD) tools** inside `sandbox-exec`, not GNU tools as in earlier Linux runs. Shell
  scores may be a little off.
- **Prompt and thinking switch:** one shared system prompt (p2) was chosen on our earlier tests, a judgement call.

## 7. Reproducing it

Results are in `benchmarks/runs-vendor-nothink/naked/<run>/seed<N>/`, one JSON and one Markdown file per task. The runs here
are `bonsai25-p2` (Bonsai 2.5 27B), `bonsai-p2` (Bonsai 2 9B), `gemma-p2`, `ornith-p2` and `olala-p2-grammar`. The model
entries are in `benchmarks/models.json`. The Bonsai entries use a `rawprompt` setting: the harness builds the ChatML prompt,
appends the empty closed think block and calls `/v1/completions` on LM Studio (port 1234). For example:

```
python3 benchmarks/repeat.py --mode naked -m bonsai25-p2 --seeds 42,43,44 --sampling vendor-nothink
```

LM Studio must be running with its server enabled. The harness unloads other models and loads the one it needs.

The MTP run (`bonsai25-mlx-mtp-p2`) uses an `inprocess` entry instead: the harness loads the pack with PrismML's loader and the
head, counts drafted and accepted tokens per request into `gen_stats.jsonl` next to the results, and needs the venv from
section 4 (LM Studio is not used, so unload its models first to free memory):

```
~/Lab/bonsai-mlx-venv/bin/python benchmarks/repeat.py --mode naked -m bonsai25-mlx-mtp-p2 --seeds 42,43,44 --sampling vendor-nothink
```

## 8. Takeaways

1. **Check the token counts, not only the pass rate.** A model that ignores your thinking switch burns its whole budget
   (1500 tokens per answer for Bonsai, against about 56 once thinking was really off) and may never reach an answer.
2. **Don't trust a request field because it is documented.** The same field is honoured by one server and ignored by another.
   When it matters, build the prompt yourself.
3. **Size still wins.** In this suite, a 27B model at 2-bit beat the 4-bit and 6-bit models of roughly 1B-active to 9B size
   by a wide margin, at roughly a third of their speed (different engines, so indicative only).
4. **Quantization to 2 bits is usable.** Both Bonsai models answered cleanly and stopped on their own. We did not test their
   accuracy against a higher-precision build, so we cannot say how much the 2-bit format costs.
5. **Check what your runtime actually loads.** The 27B's speed-up head was in the download folder the whole time, and
   LM Studio never used it (draft-token counter at zero). With PrismML's loader it brought about 30% more speed at no cost in
   output, and one draft token per round was enough.
