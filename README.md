# Local AI Tester

A fair league table of local AI models, tested on a real home PC, plus the free tester programme that produced it.

**Chart:** open `index.html` (or the PDF) — all 32 tested models ranked, plain-English guide included, no gobbledegook.

## How it works
- Every model gets the same exam: 12 tasks (coding, reasoning, following instructions, honesty), same prompts, same settings.
- Top models take a harder 24-task tie-break, each task asked two ways; a task only counts if both pass.
- Speed (tokens/sec), graphics-card fit (GPU %) and download size are measured and shown, but never used to rank across hardware tiers.
- Fairness is the top priority: no rule-bending for any model. Incomplete results stay marked pending.

## Test PC
Ryzen 7 5800X3D, GTX 1660 SUPER 6GB, 32GB RAM, Windows 11 Pro. Models run with Ollama; coding answers are run and checked in a Docker sandbox with no internet.

## Winner (17 Dec 2026 edition)
gemma-4-12b, 21/24 tie-break. Best everyday pick on a 6GB card: gemma4:latest (20/24, full GPU, ~90 tok/s).

## Living list
New models are tested the same way and slotted into the list where their score puts them. Check the edition date for the newest results.

## Licence
MIT — free to use, copy and change; keep the copyright notice. See LICENSE.

Donations welcome, never required.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B2O72CO046)
