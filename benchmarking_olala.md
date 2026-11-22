# Benchmarking Olala 7A1B, Ornith 9B and Gemma 4 E4B on a Mac, and making a model that never stops shut up

*Observations from a small local benchmark, 22 November 2026. Three seeds, 40 tasks, one laptop. Treat the numbers as
indications, not a ranking.*

## TL;DR

- We compared three small models on 40 short coding tasks with reasoning switched off: OVHcloud's new **Olala-v1.0-mini-7A1B**
  (a Mamba/attention/MoE hybrid, about 1B active parameters), **Ornith 1.5 9B** and **Gemma 4 E4B**.
- The totals are too close to rank (24.7 to 27.3 out of 40, with a seed-to-seed spread of 1.2 to 2.0). Each model is good at
  something different: Olala at Python, Gemma at regex, Ornith at kubectl and shell.
- Turning reasoning off is **not the same call on every runtime**. Olala wants `reasoning_effort: "disabled"`. Gemma ignores
  `enable_thinking: false` in LM Studio and needs `reasoning_effort: "none"`.
- With reasoning off, **Olala often keeps writing after its answer** and never closes its turn: 15 of 120 attempts ran to the
  2048-token limit, against 0 of 120 for the other two. It happens on CPU too, and with OVH's other, undamaged quantized file
  (`q8_0-safe2`: 17 of 120), so it is not a Metal bug or a bad quantization. We reported it to OVH (discussion #4).
- A **grammar that allows exactly one code block** fixes it: 626 to 67 tokens per answer on average, 263 s to 41 s per seed,
  with no loss of score. It only works on the raw `/completion` endpoint of the OVH llama.cpp fork.

## 1. Setup

| | |
|---|---|
| Machine | Apple M4 Pro, 24 GB unified memory, macOS |
| Olala | `Olala-v1.0-mini-7A1B-q6_k.gguf` (6.3 GB) on OVH's llama.cpp fork (commit `55c22dca0`, Metal), `-ngl 99 -fa 1 -c 16384` |
| Ornith, Gemma | MLX 4-bit builds served by LM Studio |
| Suite | 40 tasks: 12 Python, 10 kubectl, 8 regex, 5 SQL, 5 shell. Graded by hidden tests, not by eye |
| Protocol | Single shot, no retries, reasoning off, seeds 42, 43, 44, `max_tokens` 2048 |
| Sampling | Olala: temperature 0.8, top_p 0.9, top_k 40 (OVH's recommendation). Ornith and Gemma: 0.6, 0.95, 20 |

Olala's architecture is not in upstream llama.cpp, Ollama or LM Studio. You have to build OVH's fork
(`github.com/OVHai-LLM/llama.cpp`, Mac flags `-DGGML_METAL=ON -DLLAMA_USE_PREBUILT_UI=OFF`). We picked the `q6_k` file because
OVH's model card calls it the fastest quantized file on Metal and measures no quality loss against BF16. It also withdrew its
4-bit build as measurably worse.

The three models do not share a backend or a quantization: Olala is GGUF q6_k on llama.cpp, the others are MLX 4-bit on LM
Studio. Scores are comparable in spirit. **Speeds are not.**

## 2. Step one: switch reasoning off, per model

| Model | What works | What does not |
|---|---|---|
| Olala | `"reasoning_effort": "disabled"` in the request body (also works inside `chat_template_kwargs`) | `enable_thinking: false` does nothing. `"none"` gave one long answer with reasoning leaking into the content (one sample, not verified further) |
| Ornith | `chat_template_kwargs: {"enable_thinking": false}` | |
| Gemma (LM Studio) | `"reasoning_effort": "none"` | `enable_thinking: false` is ignored: reasoning on 8 of 8 test tasks and 34 of 40 in the first full run |

On Gemma the difference was large. Over 8 test tasks, `reasoning_effort: "none"` averaged 78 tokens, against 841 with
`enable_thinking: false`. Our first Gemma run therefore was not a no-reasoning run at all (511 tokens per answer, 454 s,
against 54 s later). We only noticed because we counted reasoning characters per attempt. **Check this on your own setup.**

For Olala the chat template, when reasoning is disabled, ends the prompt with an empty, closed `analysis` channel. In every
run, `reasoning_content` stayed empty.

## 3. Step two: pick a system prompt

We tried three prompts, one seed, all 40 tasks, per model:

| Prompt | Text |
|---|---|
| p1 | "You are a terse expert. Give the shortest correct solution as one code block. Never explain, never add tests, comments or usage examples." |
| p2 | "Reply with exactly one code block and nothing else. Shortest correct code. No prose, comments, docstrings, type hints, tests or examples." |
| p3 | "Code only. Shortest correct solution. No comments, no explanation." |

| Model | p1 | p2 | p3 |
|---|---|---|---|
| Olala | 17/40, 589 tok | 23/40, 586 tok | 19/40, 687 tok |
| Ornith | 26/40, 101 tok | 28/40, 60 tok | 33/40, 59 tok |
| Gemma | 26/40, 58 tok | 26/40, 57 tok | 27/40, 60 tok |

Totals across the three models were 69, 77 and 79. We went with **p2**, because it had the lowest mean tokens and the fewest
limit hits. That was a judgement call: p3 scored two points higher, mostly from Ornith, and a single seed can't separate
them. We also forbade type hints in p2 on purpose: an early grader matched `def to_roman(n)` literally and failed Gemma's
`def to_roman(n: int)`, even though the code was right.

## 4. Results

p2, reasoning off, three seeds, mean ± SD:

| Model | Total /40 | regex /8 | python /12 | kubectl /10 | sql /5 | shell /5 | Mean tokens | Limit hits | s/seed |
|---|---|---|---|---|---|---|---|---|---|
| Gemma 4 E4B (MLX 4-bit) | **27.3 ± 1.2** | 7.3 ± 1.2 | 7.3 ± 0.6 | 7.3 ± 0.6 | 4.0 ± 0.0 | 1.3 ± 0.6 | 58 | 0/120 | 54 |
| Ornith 1.5 9B (MLX 4-bit) | **26.3 ± 1.5** | 5.0 ± 1.0 | 5.3 ± 0.6 | 8.3 ± 0.6 | 4.3 ± 0.6 | 3.3 ± 0.6 | 58 | 0/120 | 68 |
| Olala 7A1B q6_k, plain | **24.7 ± 1.5** | 2.0 ± 0.0 | 10.0 ± 1.0 | 6.7 ± 1.2 | 4.7 ± 0.6 | 1.3 ± 0.6 | 626 | 15/120 | 263 |
| Olala 7A1B q6_k, grammar (section 6) | **27.0 ± 2.0** | 5.0 ± 1.0 | 9.3 ± 1.5 | 6.0 ± 1.0 | 5.0 ± 0.0 | 1.7 ± 0.6 | 67 | 1/120 | 41 |

What we read from it:

- **No overall winner.** The three totals sit within about 2.6 tasks, and the seed spread is 1.2 to 2.0.
- **Different strengths.** Gemma is clearly best on regex. Olala is clearly best on Python (10.0 and 9.3, against 5.3 to
  7.3). Ornith tends to lead on kubectl and shell, but the kubectl gap is within noise. SQL is level.
- **Shell is weak for everyone.** For Olala these are wrong commands, for example `grep -c "ERROR"` counts any line containing
  the text and returned 4 instead of 3.
- **Olala's plain row is slow for one reason:** it writes far more than it needs to. See below.

## 5. The limitation: Olala does not close its answer

With reasoning disabled, Olala often writes the code and then carries on:

```
def spiral_order(matrix): ...

But wait, the requirement: reply with ONLY the code in one code block. The code above includes comments? Actually no ...
```

On regex and shell tasks it often writes no code fence at all and reasons inline in the answer. Generation ends with an
end-of-sequence token only after hundreds or thousands of tokens, or at the limit.

### What the raw output shows

We looked at the raw tokens through `/completion`. The model opens the `final` channel itself (the first generated tokens are
`<|channel_start|>`, `final`, `<|content|>`), writes the answer, and then **never emits `<|channel_end|>` or `<|im_end|>`**.
The chat template and OVH's parser behave as designed. The model does not end its turn.

### Not a Metal bug, not a bad quantization

We ran the full benchmark again in two more configurations, same prompt, same seeds:

| Configuration | Score /40 | Limit hits | Mean tokens |
|---|---|---|---|
| `q6_k`, Metal | 24.7 ± 1.5 | 15/120 | 626 |
| `q6_k`, CPU only (`-ngl 0 -t 8`) | 25.3 ± 1.2 | 14/120 | 558 |
| `q8_0-safe2`, Metal | 23.3 ± 2.5 | 17/120 | 599 |

The rate is the same everywhere, about 12 to 14%, and the scores are within the seed spread. Which attempts ramble differs
from one configuration to the next (Metal vs CPU: 11 Metal only, 10 CPU only, 4 both; `q6_k` vs `q8_0-safe2`: 8, 10 and 7), so
the overall rate looks like a property of the model, not of our hardware or file.

The `q8_0-safe2` run was prompted by a public discussion on the GGUF repo (#3) reporting that the imatrix `q6_k` and `q5_k_m`
files contain many degenerate experts, mostly in layers 0 and 1, and that `q8_0-safe2` does not. We did not verify that claim.
Our result only says that those experts are not what makes the model fail to stop.

A third-party write-up of the model card reports a similar figure (15.0% of responses hit the token limit while still
reasoning); we could not check it against the original. We also cannot see what precision the fork uses for the Mamba
recurrent state, and other runtimes' notes say long generations can loop with bfloat16 state. We could not test that.

### What did not help

On the six tasks that rambled most, two seeds each (12 samples per variant, so only a rough guide):

| Variant | Pass /12 | Mean tokens | Limit hits |
|---|---|---|---|
| Baseline (p2) | 4 | 1476 | 3 |
| Prefill the `final` channel | 5 | 1394 | 7 |
| Stop string at the closing fence | 2 | 722 | 1 |
| Prefill final plus stop string | 4 | 602 | 3 |
| Prompt: "stop immediately after the closing fence" | 1 | 1332 | 6 |
| Prompt: "the reply is one block, then the end of the message" | 4 | 1084 | 4 |

Prompts did nothing useful, prefilling the channel did nothing useful, and a stop string only cuts the output when the model
actually writes a closing fence.

## 6. The workaround: a grammar

A grammar is a rule the server enforces while the model writes. After each token, any token that would break the rule is
discarded. Ours allows exactly one fenced code block:

```
root ::= "```" [a-z]* "\n" [^`]+ "```"
```

When the model writes the closing fence, the rule is complete and the server ends generation. The model cannot ramble
afterwards. On the same six tasks it gave 0 limit hits and 57 tokens on average (with the `final` channel prefilled).

The snag: on `/v1/chat/completions` the fork parses every reply as channel-structured output and answers **HTTP 500**
("model produced output that does not match the expected peg-native format") for any grammar. So we render the chat template
with `/apply-template` and send the result to `/completion` with the grammar, prefilling
`<|channel_start|>final<|content|>`.

Full run, 40 tasks, three seeds: **27.0 ± 2.0 out of 40, 67 tokens per answer, 1 limit hit in 120, 41 s per seed.** That is
about 9 times fewer tokens and 6 times faster than plain Olala. The score difference (27.0 against 24.7) is inside the noise.
The grammar fixed 20 individual results and broke 13, so it changes outcomes in both directions. Regex is where it helps most
(2.0 to 5.0 out of 8), because those were the tasks where the model used to reason inline without a fence.

Two limits to know about: the grammar forbids backticks inside the code, so shell commands using backtick substitution would
break. And it makes Olala's setup different from the other two, which is why it is a separate row.

## 7. Caveats

- **Small sample.** Three seeds, 40 tasks. Differences under about two tasks are noise.
- **Different engines and quantizations** (GGUF q6_k against MLX 4-bit). Do not compare speeds across models.
- **Shell tasks were graded with macOS (BSD) tools** inside `sandbox-exec`, where earlier Linux runs used GNU tools in
  `bwrap`. Shell scores may be a little off.
- **The prompt choice was a judgement call** (section 3).
- **The stop-variant table** uses tasks chosen because they rambled earlier, with 12 samples each.
- **Memory was tight.** The Mac was using about 3.5 GB of swap during the runs.
- **We reported the stopping behaviour to OVH** as discussion #4 on the GGUF repository
  (`huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B-GGUF/discussions/4`, opened 22 November 2026). GitHub issues are disabled on
  their llama.cpp fork, so the Hugging Face Community tab is where they take feedback. At the time of writing there is no reply.
  Their answer may change the picture, for example if it is a known issue or has a setting we missed.

## 8. Reproducing it

Everything lives in this repository. Results are under `benchmarks/runs-vendor-nothink/naked/<model>/seed<N>/`, one JSON and
one Markdown file per task. The `*-p2` folders are the runs in section 4, `olala-p2-cpu` is the CPU check and
`olala-p2-grammar` is section 6 and `olala-p2-q8safe` is the `q8_0-safe2` check. To make the harness work on a Mac we replaced `/proc` reads with `vm_stat` and `sysctl`,
`bwrap` with `sandbox-exec`, and `systemd-inhibit` with `caffeinate`, and added an external-server mode for LM Studio and a raw
`/completion` mode with a grammar.

## 9. Takeaways

1. A model that is good at a task can still be unusable by default. Look at token counts and limit hits, not only pass rates.
2. "Disable reasoning" is a per-model, per-runtime setting. Count reasoning characters per attempt to confirm it worked.
3. When a model will not stop, a grammar that describes the end of the answer is stronger than a prompt that asks for it.
4. Re-run before you blame the hardware. Our first CPU check on 12 samples suggested a Metal problem. The full 120-attempt
   run showed there wasn't one.
