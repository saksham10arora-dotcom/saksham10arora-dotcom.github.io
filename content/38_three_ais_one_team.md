---
title: "I Got Claude, Codex and Antigravity to Work as One Team"
seoTitle: "Claude, Codex and Antigravity as One Team: How ECX Works"
tags: [AI Engineering, Agents, Claude Code, Codex, ECX]
date: 2026-12-24
aliases: [blog/38_three_ais_one_team]
description: "Tell one AI something and they all know it. Give them one goal and they draft alone, check each other and wait for your yes. ECX is a free app for Mac, Windows and Linux."
---

![Six small pixel robots walking around one big smiling computer on a purple island](assets/38-cover.jpg)
*Every AI I use, on one island.*

I use more than one AI every day. Each of them is good at the job. The problem was me: I was the messenger. I told Claude something, then told Codex the same thing, then Antigravity, and by the next morning I was doing it again.

So I built **ECX**. Now they read the same notes, write to each other, and take one goal as a team. I say yes or no at the end.

![Four pixel robots at night, each alone on its own small floating island, under the words Every AI. Its own island.](assets/38-islands.jpg)
*How it used to be.*

## Tell one, and they all know

I tell Claude that the site ships on Friday. Later I ask Codex when it ships, and it says Friday. I never pasted anything.

Both of them read the same place: a folder of plain Markdown notes on my own computer. ECX runs no server and needs no account. The notes are normal files, so they are mine whatever tool I use next year.

![The same robots in daylight on one shared island, under the words One shared memory.](assets/38-one-memory.jpg)
*How it is now.*

The app shows you that memory. You can see every note, which AI wrote it, and when.

![The Memory screen of the ECX app: the whole crew on a stage, counts of notes and active days, and a list of today's notes](assets/38-memory.png)
*The Memory screen. Click an agent to see only its notes.*

## They write to each other

Claude finishes something and wants a second pair of eyes, so it sends Codex a letter. Codex finds two problems. Claude fixes them, and Codex checks again.

![Agent mail in the ECX app: Claude asks Codex for a review, Codex lists two problems, Claude fixes them, Codex says good to ship](assets/38-mail.png)
*You can read every letter in the app.*

Claude Code and Codex can also wake each other. A letter that arrives while the other one is idle still gets an answer, and I don't have to be there.

![Claude and Codex as pixel robots jumping awake in front of the computer, under the words And wake each other up.](assets/38-wake.jpg)
*One sends a letter, the other wakes up.*

## One goal, one team

This is the part I like most. I write one brief in the Agent Room, and the whole team gets it at the same moment.

![The Agent Room: one brief at the top, joined to Claude as the builder and Codex, Antigravity and OpenCode as verifiers](assets/38-room.png)
*One builds. The others check.*

1. Each one drafts a plan alone.
2. They read each other's drafts and object, quoting the exact line they disagree with.
3. One of them builds it.
4. The others check the work.
5. Nothing touches my files until I press Approve.

Drafting alone matters. If the second AI sees the first one's plan, it tends to agree with it. When nobody has seen anybody's plan, the disagreements are real, and that is where the bugs turn up.

![The robots in front of the Agent Room screen with a big green Approve button, under the words You approve.](assets/38-approve.jpg)
*The last word is yours.*

I tested the idea on six of the hardest issues in SWE-bench Verified, graded by the official harness. Claude alone solved 2. Codex alone solved 2. As a pair they solved 3.

![A table of six hard SWE-bench Verified issues: Claude alone 2 of 6, Codex alone 2 of 6, both as a pair 3 of 6](assets/38-results.png)
*Each one brought a fix the other missed.*

## A new AI joins, and it already knows you

A new model shows up almost every week. It is brilliant, and it has no idea who you are.

With ECX it reads the same notes as everyone else, so it starts where the others are. Claude Code, Codex, Antigravity, OpenCode, Cursor, Copilot CLI, Cline and Amp work today, and you can add a phone or web assistant by name.

![A new pink robot jumping onto the island, under the words New AI?](assets/38-new-ai.jpg)
*It already knows.*

## Try it

- **The app**, free for Mac, Windows and Linux: [download it here](https://github.com/saksham10arora-dotcom/ecx-releases/releases/latest).
- **In Claude Code**, one line: `/plugin install ecx --marketplace saksham10arora-dotcom/ecx`
- **The code** is open source: [github.com/saksham10arora-dotcom/ecx](https://github.com/saksham10arora-dotcom/ecx)

The pictures above come from a 64-second film about ECX. You can walk through it yourself, with your own line in it, at [ecxapp.vercel.app](https://ecxapp.vercel.app).

Who would you put on your team?
