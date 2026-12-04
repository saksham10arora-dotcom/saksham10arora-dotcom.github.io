---
title: A 748B Model Ran on One RTX 4090. On a Long Prompt, You Wait 197 Seconds First.
tags: [AI Engineering, Inference, Serving, Benchmarks]
date: 2026-12-04
aliases: [blog/36_748b_on_one_4090_read_the_clock]
description: "Axel Labs served DeepSeek-V4.1-Flash at release precision on one active RTX 4090 and 468 GiB of host RAM. The 78.76 tok/s headline is real, and so are the 42.81 and the 196.90 second wait."
---

**78.76 tokens per second** from a 748-billion-parameter model on one RTX 4090. No re-quantization. Then the same machine took **196.90 seconds** to produce its first token on a long prompt.

Both numbers come from the same post by Axel Labs, which hit the Hacker News front page this week. I like it because they published the second one at all.

## What actually ran

DeepSeek-V4.1-Flash, the official FP8 + MXFP4 weights, 510.3 GB. A 24 GB card obviously does not hold that. The rest of the machine:

- one AMD EPYC 9534 socket
- **468.1 GiB** of resident host RAM, 0 B of swap
- one active 4090, showing 22.7 GiB of VRAM in use (three other cards installed, sitting idle)

So "on one RTX 4090" is true the way "I moved house on one bicycle" would be true if a truck carried the furniture. The founder says as much in the HN thread: the GPU isn't doing this alone.

## Three speeds, one box

| Workload | What they measured |
|---|---|
| One filmed request, 6,862 output tokens (an SVG pelican) | 78.76 tok/s decode, 4.50 s to first token |
| 18 shorter prose and coding requests, 256-token cap | 42.81 tok/s decode, in aggregate |
| 127,993-token log, find three values | 196.90 s to first token, 199.95 s total |

The headline figure is **1.84x** the figure from the broader prompt set. Nothing dishonest there, the post says speed depends on workload. But only one of those numbers fits in a title.

## The long prompt is the real result

The model got all three values right, one planted near the start, one in the middle, one at the end. Good.

Now do the division. 127,993 tokens in 196.90 s is about **650 tokens per second** of prompt processing, if you charge the whole wait to prefill. And that wait is **98.5%** of the request. The 59.69 tok/s decode speed covered the last 3 seconds.

For chat, nobody cares. For an agent that reads a repo or a day of logs, this is the whole product. Three and a half minutes per cold read adds up fast if your loop does it ten times.

## What I take from it

- **Report time to first token next to throughput, always.** Decode tok/s answers "how fast does it type". It says nothing about how long it reads.
- **Benchmark your own prompt lengths.** A 256-token coding request and a 128K log are different machines wearing the same name.
- **Name the whole bill.** The GPU is in the title. The half terabyte of server RAM is what makes it work.
- **One filmed run is a demo.** The 18-request average is closer to a benchmark, and even that is one setup, self-reported.

Still a nice piece of work. Serving a model this size at original precision on a single machine is not something I'd have bet on, and they shipped the prompt, output and receipt so you can check the arithmetic. Whether it gets cheaper is their next test: DDR4, and how much of the model really needs to live in fast memory.

My projects are at [github.com/saksham10arora-dotcom](https://github.com/saksham10arora-dotcom).

Source: [Axel Labs, "Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090"](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) · [HN discussion](https://news.ycombinator.com/item?id=50751970)
