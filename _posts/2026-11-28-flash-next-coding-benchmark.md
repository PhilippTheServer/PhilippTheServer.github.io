---
layout: post
title: "Flash-Next: Decode Speed and Coding Time"
subtitle: "On 225 Aider exercises, the slower-decoding profile solved more exercises and took less time per exercise on average."
date: 2026-11-28 00:10:00 +0100
tags: [llm, testing]
description: "I tested two Flash-Next profiles on 225 coding exercises and measured how decode speed, test passes, and agent timeouts shaped the result."
---

Atlas is my home server: a 16-core AMD Threadripper PRO 3955WX, 96 GB of ECC RAM, and one Radeon AI PRO R9700 with 32 GB of VRAM. It runs Proxmox, and I pass the GPU through to a Linux VM with 48 GiB of RAM. Before this experiment, that VM served Qwen3.8-27B for my coding agents through `llama.cpp`. I've written about the [local inference setup](/posts/atlas-agentic-ops/) and separately about [how llama-swap loads models on one GPU](/posts/llama-swap-model-swapping/).

## The problem

I wanted to see if Qwen3.8 Flash-Next could do a better job on code without buying another GPU. Flash-Next is a mixture-of-experts model: it uses only some of its expert weights for each token, but it still needs access to all of them. I also wanted a 128K context window so the agent had room for source files and test output. That meant budgeting for the attention cache as well as the weights.

[Strata](https://github.com/Niko1221/Strata) made it possible on the hardware I had. It lets some experts run on the CPU rather than keeping every weight on the GPU, and I used its 8-bit attention cache to keep context memory down. Even the smaller `IQ2_XS` build was using 31.4 GiB of VRAM after a 128K test prompt. That was a snapshot, not a peak, but it gives you an idea of how much room there was to rearrange the furniture. I got both that build and the higher-precision `IQ3_XXS` build running at 128K.

Getting a reply back told me the model fit. It didn't tell me which build to serve. IQ2 decoded faster, but IQ3 solved 27 more of Aider's coding exercises and took about 14% less time per exercise on average. To make sense of that, I had to look at what each stopwatch actually measured.

## Working through it

For the November 19 decode check, I ran three trials per profile at each of two prompt lengths: 1,441 and 45,089 input tokens. Each trial generated 256 tokens, with greedy decoding, thinking disabled, and no prompt cache. Median output speed fell from 71.8 to 61.9 tokens per second at the shorter length and from 81.2 to 70.0 at the longer one. That is a useful measurement when both sides have the same amount of text to generate. A coding task makes no such arrangement.

The Aider comparison used the same runner and the same 225 Polyglot exercises across six languages. Aider ran one exercise at a time and asked for whole-file edits. If the first edit failed, it could feed the test output back for one more attempt. Both profiles used the same 128K context limit, medium reasoning, and sampling settings (temperature 1.0, top-p 0.95, top-k 20). The IQ2 baseline started on November 18; the IQ3 run followed on November 19.

| Setup | First-attempt passes | Final passes | Median time | Mean time |
| --- | ---: | ---: | ---: | ---: |
| Aider · IQ2_XS · medium reasoning | 58/225 | 155/225 (68.9%) | 48.5 s | 99.3 s |
| Aider · IQ3_XXS · medium reasoning | 84/225 | 182/225 (80.9%) | 49.7 s | 85.4 s |

Pairing results by exercise makes the difference easier to interpret: 35 exercises passed only with IQ3, and eight passed only with IQ2. IQ3 also generated about 1.10 million completion tokens against IQ2's 1.36 million, a reduction of about 19%. In these runs, the slower decoder had less output to generate and produced more passing first edits. Both observations help explain why raw decode speed was a poor predictor of exercise time. The stopwatch also includes work such as compiling and running tests, and I didn't isolate how much each component contributed.

The median actually went up by 1.2 seconds. I'd call IQ3 faster across this batch, but I wouldn't expect to feel that improvement on a typical individual exercise. I'd also treat this as a comparison of two deployable profiles: their low-RAM settings differed, and I ran each profile once with sampling enabled. The pairing shows which exercises changed outcome in those runs; it doesn't tell me how often the same exercises would flip on a rerun.

### OpenCode and the cost of the long tail

On November 19–20 I ran IQ3 through OpenCode on the same exercises, with thinking disabled. The agent could inspect files, edit them, run tests and try again within a 600-second limit. I scored the resulting files with the original exercise tests, even if the agent timed out. OpenCode's edit-and-test loop has no equivalent to Aider's first attempt.

| Setup | First-attempt passes | Final passes | Median time | Mean time |
| --- | ---: | ---: | ---: | ---: |
| Aider · IQ3_XXS · medium reasoning (reference) | 84/225 | 182/225 (80.9%) | 49.7 s | 85.4 s |
| OpenCode · IQ3_XXS · medium reasoning (not run) | — | — | — | — |
| OpenCode · IQ3_XXS · thinking off | — | 196/225 (87.1%) | 44.6 s | 140.7 s |

OpenCode had **23 agent timeouts**. One of those still passed the final tests: the code was finished, even if the agent hadn't reached the same conclusion. An exit status tells me how the process ended; the tests tell me what it left behind. I want both in the results.

I changed the harness and the reasoning setting together, and I didn't run an OpenCode control with medium reasoning. The two setups are useful to compare as workflows, but the extra 14 passes can't be attributed to turning thinking off. The shorter median is useful if I'm watching one task; the higher mean and the timeouts matter when I've queued 225 of them.

## The solution

I keep a test result, an elapsed time, and an agent timeout flag for each exercise. A small example shows why these fields stay separate: the last exercise counts as both a pass and a timeout.

```python
from statistics import mean, median

# Illustrative rows: (passed final tests, elapsed seconds, agent timed out)
results = [(True, 33.2, False), (False, 44.6, False), (True, 600.0, True)]
passed, seconds, timed_out = zip(*results)
print(f"{sum(passed)}/{len(results)} passed; {sum(timed_out)} timed out")
print(f"Median: {median(seconds):.1f}s; mean: {mean(seconds):.1f}s")
```

## Conclusion

I chose IQ3 for Atlas based on the same-runner Aider results: more passes and less total exercise time at the same context limit. I'll keep recording exit status alongside those exercise summaries, too, so a passing score can't hide a ten-minute wait or a failed agent exit. And before I infer much about my own repositories from Polyglot, I'd [benchmark the tasks I actually run](/posts/benchmark-your-own-tasks/). The compiler already does a decent job of keeping me grounded.
