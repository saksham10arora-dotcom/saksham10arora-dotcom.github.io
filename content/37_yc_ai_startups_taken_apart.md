---
title: I Took Apart All 1,617 AI Startups YC Has Funded Since 2024
tags: [AI Engineering, Agents, Claude Code, Startups, Data]
date: 2026-12-08
aliases: [blog/37_yc_ai_startups_taken_apart]
description: "2 in 3 sell a workflow your own agent can already run. What you actually pay for is the integrations, the data, the licences and someone accountable. The 10 biggest jobs one person can run are now free Claude Code and Codex skills."
---

**2 in 3 of YC's AI startups since 2024 sell a workflow your own agent can already run.** What you pay for is everything around that workflow: the bank feed, the licence, the Westlaw subscription, the person who is liable when it goes wrong.

I kept seeing AI startups sell things my own agent already does in a terminal. So I took apart every AI company YC has funded since 2024, 1,617 of them, and asked one question about each: could one person with Claude Code or Codex run the core workflow? Then I turned the ten biggest jobs where the answer is yes into free skills.

![The everything-ai preview card: YC's 1,617 AI startups, taken apart. 2 in 3 sell a workflow your agent can already run. A strip of 1,617 dots and three small mascots for Claude Code, Codex and your own agent](assets/37-cover.png)
*The project is called everything-ai. The site is [yc-fyi.vercel.app](https://yc-fyi.vercel.app), the code and data are on [GitHub](https://github.com/saksham10arora-dotcom/everything-ai).*

## How it was made

The data is YC's public directory through the [yc-oss API](https://github.com/yc-oss/api): 6,413 companies. The AI startups are the ones from 2024 onwards whose one-liner or tags mention AI, LLMs or agents. That leaves 1,617.

Claude Haiku labelled each one with three things: the job it does, who it sells to, and whether one person could run the core workflow with an agent. The answers are **yes** (rebuildable whole), **partly** (your agent runs the workflow, the product adds the rest) and **no** (the value is hardware, data, licences or contracts). Then it split each of the 52 jobs into two lists: what your agent can do, and what the product adds on top.

Before trusting any of that, I tested the labelling prompt itself. More on that below, because it failed.

## The split

![The dot chart from the site: 8 percent, 134 startups one person can rebuild whole; 59 percent, 954 where your agent runs the core workflow and you pay for integrations, data and support; 33 percent, 529 that cannot be rebuilt this way](assets/37-dots.png)
*One dot per startup. On the site, hovering a dot shows the startup and clicking it takes it apart.*

- **8% (134)** one person could rebuild whole with an agent. Grading tools for teachers, exam prep, simple research assistants.
- **59% (954)** sell a workflow your agent can already run, plus things it can't hand you: integrations, proprietary data, support, compliance.
- **33% (529)** can't be rebuilt this way at all. Chips, robots, biotech, payments, anything regulated.

That middle 59% is the interesting part, and it is also where the "it's just a wrapper" argument goes wrong. Most of these companies aren't wrappers. They're workflows with a sales team, and the sales team is selling the part your agent can't do.

## What you actually pay for

Here is Balance, an AI accounting startup from Winter 2026, taken apart on the site.

![The site's teardown of Balance, shown as an exploded stack: three white layers your agent can do (categorize transactions, match invoices, draft tax workpapers) and three dark layers you pay for (live bank feeds, licensed cpa review, tax filing liability)](assets/37-balance.png)
*White layers: what your agent can already do. Dark layers: what the product adds. The verdict and the matching free skill sit underneath.*

Your agent can categorize a bank export, match invoices and draft tax workpapers today. What it can't give you is a live bank feed, a licensed accountant signing off, or someone who carries the liability if the filing is wrong. That is a real business. It just isn't a prompt.

The "no" pile looks very different. Corgi, a Summer 2024 fintech, is one dark layer after another.

![The teardown of Corgi: one white layer your agent can do (reconcile ledgers) and four dark layers you pay for (state money licenses, bank and card rails, pci dss compliance, fraud loss liability)](assets/37-corgi.png)
*The moat is the licence, not the model.*

Every "no" I looked at has the same shape. The model is never the moat. The moat is whatever is annoying to get: licences, hardware, data, integrations, trust.

## YC's newest batches are harder to rebuild

I didn't expect this one. Split by batch, the share your agent could run sits between 64% and 75% from Winter 2024 to Spring 2026, then drops.

![Line chart by YC batch from Winter 2024 to Fall 2026. The share your agent can run the core workflow (yes plus partly) sits around 71 percent and falls to 53 percent in Summer 2026 and 55 percent in Fall 2026. The share one person can rebuild whole falls from 7 to 14 percent in early batches to 2 percent in Fall 2026](assets/37-batches.png)
*1,599 startups with a finished batch. The 2027 batches (18 so far) are left out.*

Summer 2026 is at 53% and Fall 2026 at 55%. The "rebuildable whole" line falls from a 14% peak in Winter 2025 to 2% in Fall 2026. Either YC is picking harder problems, or founders stopped pitching things a coding agent can do in an afternoon. Probably both. This is the same period people started calling these companies "harness startups", so the numbers back the vibe, at least for YC.

## The 10 skills

The ten biggest jobs one person can run became skills for Claude Code and Codex. Together they cover the core job of 377 of the startups.

![The skills section of the site: ten rows, each with how many YC startups sell that job, the skill command and what its test run did](assets/37-skills.png)
*Each row: how many YC startups sell that job, the skill, and what happened when it ran on a real input.*

| Skill | YC startups selling this job | What the test run did |
|---|---:|---|
| `/evals` | 69 | Graded the prompt that labelled this dataset. 13/20, three real bugs |
| `/due-diligence` | 54 | A 1,200-word sourced memo on the AI evals market |
| `/outbound` | 48 | Picked two startups to pitch, cited the page behind every hook. Sends nothing |
| `/security-audit` | 44 | 5 high-severity findings in one of my own public repos, all fixed since |
| `/bookkeeper` | 43 | Caught a duplicate charge I planted in a bank statement |
| `/contract-review` | 35 | Flagged the one-sided clauses in a freelance contract and wrote the pushback |
| `/data-analyst` | 34 | Answered three questions on this dataset with a script, a chart and a significance test |
| `/reg-watch` | 21 | Mapped a student app to India's DPDP Act with sections and deadlines |
| `/tutor` | 19 | Asked diagnostic questions before teaching anything |
| `/doc-extract` | 10 | Turned four invoice PDFs into one CSV and caught a planted wrong total |

Every run is saved in the repo under `examples/`, inputs included. One run per skill is a demo, not a benchmark.

## The eval that caught my own bug

The best run was the first one. Before labelling 1,617 startups, I pointed `/evals` at the labelling prompt itself.

![The evals example on GitHub: 20 cases, 13 out of 20, and three problems found: ids returned as strings were silently dropped, unclear one-liners got null labels that were never retried, and an input line could inject an extra key into every row](assets/37-evals.png)
*The run, as it sits in the repo.*

It wrote 20 test cases, scored the prompt **13/20**, re-ran the failures five times to separate real bugs from noise, and found three. The worst: when the model returned an id as a string, my script silently dropped the row. Those startups would have vanished from the dataset with no error. I fixed all three and relabelled everything. If I hadn't run the eval, the numbers in this post would be wrong in a way I'd never have noticed.

## 129 you already have

Another 129 startups sell coding agents, app builders, test writing, incident debugging, codebase Q&A and code review. Claude Code and Codex already do those jobs out of the box, so there are no skills for them. What those companies sell is the team rollout: GitHub apps, permissions, dashboards, sandboxed runners.

## What this is not

- **The labels are model judgements, not tests.** Haiku read a one-line description. Nobody rebuilt 1,617 products, and some calls are debatable.
- **A verdict is about the job, not the company.** "Partly" means your agent can run the workflow, not that the company is worthless. Most of the value is in the dark layers.
- **The skills are personal-use versions.** They don't replace a company's integrations, scale, support or accountability.

All the labels, the scripts and the runs are in the repo, MIT licensed, so anyone can check a call they disagree with.

## Try it

Type any YC AI startup, or a job like "bookkeeping", at **[yc-fyi.vercel.app](https://yc-fyi.vercel.app)** and it comes apart into what your agent does and what you pay for.

![The install section of the site: one line for Claude Code, a clone and install script for Codex](assets/37-install.png)
*One line installs all ten.*

In Claude Code:

```bash
claude plugin install everything-ai --marketplace saksham10arora-dotcom/everything-ai
```

In Codex, clone the repo and run `python3 ~/everything-ai/scripts/install.py`.

Which startup are you paying for? Look it up first.
