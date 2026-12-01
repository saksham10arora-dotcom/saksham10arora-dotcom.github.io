---
title: Anthropic Found a Quantum Attack on Lattices. Against ML-KEM-512 It Costs More Than 2^1000.
tags: [AI Engineering, Cryptography, Lean, Research]
date: 2026-12-01
aliases: [blog/35_anthropic_broke_lattices_on_paper]
description: "An internal Claude model found a quasi-polynomial quantum algorithm for some module-lattice problems, with 132 Lean-checked main theorems. Why ML-KEM survives it, which number saved it, and what to change in your own stack."
---

An internal Anthropic research model found a quantum algorithm that attacks some Ring- and Module-LWE problems in quasi-polynomial time. The independent assessment says that even 2^1000 quantum operations "would be far below its cost" for ML-KEM-512, the smallest standard parameter set. Two HN threads on it sit at 766 and 645 points.

So, did lattices just die? No. But the reason they didn't is the interesting part.

## What was actually claimed

The results live in `anthropics/formal-math/lattices`: four papers, **132 main theorems and 190 further statements**, all stated and proved in Lean 4. The README says the results "were discovered by an internal research Claude model" and that the formalization "was written by AI models". Algorithms are written as programs for a quantum word RAM, defined in about 1,000 lines of Lean. Building the whole thing takes a little over an hour on 12 cores.

The headline result runs in time n^(poly(k) · log n) for module lattices of rank k over power-of-two cyclotomic rings of degree n. For a fixed rank, that's n^O(log n). Quasi-polynomial. Way better than the exponential everyone assumed.

## Why ML-KEM survives

Look at where the two parameters sit in that exponent. The Lean statement for search Module-LWE has a bound shaped like 2^(c · k^8 · (log2 n)^2).

The attack gets scary as **n** grows. NIST's standards don't grow n. ML-KEM and ML-DSA keep n = 256 fixed and add security by raising the **rank** k. That k sits inside the exponent to the eighth power.

Plug in ML-KEM's numbers, pretending the constant c is 1:

- ML-KEM-512 (k = 2): exponent 2^8 × 8^2 = 16,384
- ML-KEM-768 (k = 3): 6,561 × 64 = 419,904
- ML-KEM-1024 (k = 4): 65,536 × 64 = 4,194,304

2^16,384 operations is not an attack. The CIRG write-up calls the cost "galactic" and says the attack "falls far short of compromising the current NIST standards." Anthropic also reported no classical improvement on mainstream lattice schemes and no quantum improvement on unstructured lattices.

A design choice made years ago, scale k not n, is what kept the deployed parameters safe. Nobody picked it to dodge this specific algorithm.

## What I take from it

The math is not my lane. The pattern is, because it's the second Lean-backed AI research drop in a week after OpenAI's matmul-exponent repo.

- **Asymptotic breaks come first, practical ones later.** CIRG itself expects the attack to "be improved in the near future". Their recommendations: keep migrating to PQC, pick the highest security level you can afford, use hybrid schemes, build crypto-agile systems.
- **If you ship anything with keys, crypto agility is now a real requirement**, not a slide bullet. Can you swap your KEM with a config change? Most student projects, mine included, can't.
- **Read where the variables sit in the bound.** The headline said "quasi-polynomial". The safety came from one parameter being fixed.

I'm adding a "can I swap the primitive without a rewrite" check to the projects on [github.com/saksham10arora-dotcom](https://github.com/saksham10arora-dotcom).

Source: [CIRG, "Initial Assessment of Anthropic's Findings on Lattice Cryptography"](https://cirg.org/statements/1/) · [anthropics/formal-math, lattices](https://github.com/anthropics/formal-math/tree/main/lattices) · [HN discussion](https://news.ycombinator.com/item?id=50707834)
