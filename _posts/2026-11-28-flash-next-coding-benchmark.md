---
layout: post
title: "Flash-Next: Decode Speed and Coding Time"
subtitle: "On 225 Aider exercises, the slower-decoding profile solved more exercises and took less time per exercise on average."
date: 2026-11-28 00:10:00 +0100
tags: [llm, testing]
description: "I tested two Flash-Next profiles on 225 coding exercises and measured how decode speed, test passes, and agent timeouts shaped the result."
---

## The problem

I ran two quantized builds of Qwen3.8 Flash-Next on Atlas to decide which one to serve for coding. The smaller `IQ2_XS` build decoded faster. The `IQ3_XXS` build passed 27 more exercises in Aider and took about 14% less time per exercise on average. The two 14% figures point in opposite directions: IQ3 decoded about 14% **slower** in the synthetic check.

That result changed which build I serve. It also made me look more closely at what the stopwatch was measuring.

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

On November 19–20 I ran IQ3 through OpenCode on the same exercises, with thinking disabled. The agent could inspect files, edit them, run tests and try again within a 600-second limit. I scored the resulting files with the original exercise tests, even if the agent timed out. There was no equivalent to Aider's first attempt.

OpenCode passed **196 of 225 exercises (87.1%)**. Its median was **44.6 seconds**, down from Aider IQ3's 49.7, but its mean rose to **140.7 seconds**, from 85.4. There were **23 agent timeouts**. One of those still passed the final tests: the code was finished, even if the agent hadn't reached the same conclusion. An exit status tells me how the process ended; the tests tell me what it left behind. I want both in the results.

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
