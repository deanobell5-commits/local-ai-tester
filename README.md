# Local AI Tester

A fair league table of 39 local AI models, tested on a real home PC, plus the free tester programme that produced it.

**Chart:** open `index.html` (or `Local-AI-Standings-2026-12-26.pdf`) — all 39 tested models ranked, plain-English guide included, no gobbledegook.

**Download:** [AI-Tester-ChatGPT-Native-Bundle2-RC3-20261221.zip](https://github.com/deanobell5-commits/local-ai-tester/releases/download/v0.2.0/AI-Tester-ChatGPT-Native-Bundle2-RC3-20261221.zip) (AI Tester 0.2.0 Bundle 2, Windows). Unblock the ZIP before extracting. If SmartScreen appears: More info, then Run anyway. Needs free Ollama; Docker is used for the coding tests.

## Current leaders (26 December 2026 edition)

- The top score of 12/12 is held by Granite 4.1 8B at No. 1 and LFM2.5 8B A1B at No. 2, with their final order to be settled by LFM2.5's tie-break run.

## How it works

- Every model gets the same exam: 12 tasks (coding, reasoning, following instructions, honesty), same prompts, same settings.
- Top models take a harder 24-task tie-break, each task asked two ways; a task only counts if both pass.
- Speed (tokens/sec), graphics-card fit (GPU %) and download size are measured and shown, but never used to rank across hardware tiers.
- Fairness is the top priority: no rule-bending for any model. Incomplete results stay marked pending.

## Test PC

Ryzen 7 5800X3D, GTX 1660 SUPER 6GB, 32GB RAM, Windows 11 Pro. Models run with Ollama; coding answers are run and checked in a Docker sandbox with no internet.

## Feedback

Tried it on your PC and hit a problem? Please report it here:
https://github.com/deanobell5-commits/local-ai-tester/issues/new

Tell us your PC specs (graphics card and VRAM especially), the model you tested, what went wrong, and add a screenshot if you can. Different-spec PCs are exactly what we need to hear from.

## Living list

New models are tested the same way and slotted into the list where their score puts them. Check the edition date for the newest results. Older files in this repo (the 32-model chart and AI Tester 0.1.2) are previous editions — use the 39-model standings and 0.1.9 above.

## Licence

MIT — free to use, copy and change; keep the copyright notice. See LICENSE.

Donations welcome, never required: https://ko-fi.com/deanobell

## Code signing policy

Free code signing provided by SignPath.io, certificate by SignPath Foundation
