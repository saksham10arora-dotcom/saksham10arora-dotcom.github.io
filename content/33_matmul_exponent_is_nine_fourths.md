---
title: OpenAI Says Matrix Multiplication Is Exactly n^2.25. Your GPU Still Does n^3.
tags: [AI Engineering, Math, Algorithms, Lean]
date: 2026-11-28
aliases: [blog/33_matmul_exponent_is_nine_fourths]
description: "OpenAI's math repo now claims the matrix multiplication exponent is exactly 9/4, with a matching lower bound and a Lean proof. What the 2.25 actually covers, what the Lean scope leaves out, and why cuBLAS doesn't care yet."
---

On November 24 OpenAI pushed a PDF to GitHub claiming the exponent of matrix multiplication, ω, is exactly 9/4. Not "below 2.26". Exactly 2.25, with a lower bound that says nobody will ever beat it. Scott Aaronson's reaction post hit 2,036 points on Hacker News.

## Why this number has been open since 1969

Multiplying two n×n matrices the schoolbook way takes n^3 multiplications. In 1969 Strassen showed you can do it in n^2.807 (that's log2 of 7). Since then humans chipped the upper bound down to about 2.371, and the question nobody could touch was the other direction: is the true answer 2? Lots of people assumed yes.

The OpenAI claim settles both sides:

- **Upper bound:** n^(9/4), posted October 2 (a September paper already had it below 2.258 over the complex numbers).
- **Lower bound, the new part:** any arithmetic circuit needs at least ⌈n^(9/4)/2⌉ multiplication or division gates, at every n ≥ 2, over every field.

So ω = 2 is dead. Matching upper and lower bounds is the thing Aaronson said he expected to be almost as hard as P ≠ NP.

## Put numbers on it

Take n = 4096, a normal layer size:

- Schoolbook: 4096^3 = 2^36 ≈ 68.7 billion multiplications.
- The 9/4 bound: 4096^2.25 = 2^27 ≈ 134 million. That's 512x fewer.
- The new floor: no circuit can do it in under 2^26 ≈ 67 million multiplication gates.

512x sounds like free money until you remember Strassen. It has been known for 57 years and cuBLAS still mostly runs the n^3 algorithm, because tensor cores make multiply-adds nearly free and the hard part is memory traffic. Fast matmul algorithms also hide big constants and tons of extra additions. The papers are about asymptotics, and I found nothing in them claiming a speedup at sizes a GPU actually sees.

## Read the scope, not the title

This is the part I'd want anyone building on AI results to copy. The repo's Lean scope note is narrower than the headline:

1. The Lean proof covers **division-free** programs computing **formal polynomial identities**. The paper's lower bound also allows division gates. The formal check doesn't.
2. The repo says about 42% of its top-line results are formalized. The rest are, in its own words, "raw research data", and "some of the unformalized results could have issues."
3. Scale: about 4,000 problems posed, 730 manuscripts kept, around three hours of ChatGPT Pro thinking compute per result, from an unreleased internal model.

None of that makes the result wrong. It means the claim you can check mechanically is "division-free circuits need n^(9/4)", and everything wider than that rests on a 1 MB PDF that humans haven't finished reading.

## What I take from it

For a student doing data science and AI engineering, two things:

- **Verified-by-Lean is now a product feature**, and the scope document is the actual spec. When a lab ships a proof, read which model of computation it covers before you repeat the headline.
- **Nothing changes in your training loop on Monday.** Your bottleneck is still bytes moved per FLOP, not the exponent. If someone ships a kernel that beats tiled n^3 at n = 4096 on real hardware, that's the post I'll write next.

I'm keeping a "what does the formal statement actually cover" check in my own eval notes at [github.com/saksham10arora-dotcom](https://github.com/saksham10arora-dotcom).

Source: [OpenAI, "The matrix multiplication exponent is nine fourths"](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) · [Lean formalization scope](https://github.com/openai/math/blob/main/lean/docs/107.md) · [Scott Aaronson's post](https://scottaaronson.blog/?p=10379) · [HN discussion](https://news.ycombinator.com/item?id=50646108)
