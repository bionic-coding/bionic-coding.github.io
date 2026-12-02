---
title: "Introducing Gemini 4 Neon"
slug: gemini-4-neon
type: source
source_url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
source_date: 2026-11-18
author: "Koray Kavukcuoglu (Google DeepMind)"
captured_at: 2026-11-18
last_source_check: 2026-11-18
raw_path: research/raw/2026-11-18/gemini-4-neon/
previous_captures: []
static: true
tags: [google, gemini, gemini-4, neon, launch-post, pricing, benchmarks, cybersecurity, gpt-6-2, sol]
---

# Introducing Gemini 4 Neon

> [paraphrased] Google's launch post on The Keyword, dated Nov 18, 2026, by Koray Kavukcuoglu. Captured with web-to-markdown (`source.md`). Three figures were downloaded and converted to PNG: the benchmark table, the AA Index cost-per-task chart, and the Gemini 4 family comparison. The five cyber charts and the Gray Swan chart were not downloaded. **Every figure below is Google's own**; the methodology page cited on each figure (deepmind.google/models/evals-methodology/gemini-4-neon) and the model card PDF were not captured.

## What it is

- Gemini 4 Neon is the middle model of the Gemini 4 family. Google places it between **Carbon** ("hardest, long-horizon projects") and **Hydrogen** ("fast everyday execution").
- Google's description: "frontier-level intelligence with fast end-to-end task completion across complex software engineering, knowledge work, and science workflows."
- Four thinking levels: low, medium, high (default), xhigh.
- 1M-token context window. Inputs listed: spreadsheets, PDFs, charts, audio, video.

## Price and availability

- **$3 per MTok input, $0.15 cached input (95% discount), $15 per MTok output.**
- The family comparison figure labels prices "$/1M In / Out (1M flat)". No long-context surcharge is stated for any Gemini 4 model.
- Family prices from the same figure:

| Model | Price, $/MTok in / out | AA Index | Thinking levels | Subscriptions |
| --- | --- | ---: | --- | --- |
| Carbon | $4 / $20 (promo $2 / $10 through Nov 30) | 60 | low, medium, high | Google AI Ultra |
| Neon | $3 / $15 | 61 | low, medium, high, xhigh | Google AI Pro & Ultra |
| Hydrogen | $1.50 / $7.50 | 54 | low, medium, high, xhigh | everyone |

- Rolling out Nov 18 in the Gemini API (Google AI Studio, paid tier), Android Studio, Gemini for business, Google Antigravity (paid Pro and Ultra), and the Gemini app (Pro and Ultra).
- **Gemini 4 Neon for cyber** goes to trusted defenders "in the coming days" through the Fairwind Program.

## Benchmark table (transcribed from `gemini_4_neon_table.png`)

Columns are Google's: Gemini 4 Neon, Claude Opus 5.5, GPT-6.2 Sol. Effort settings for the comparison models are not stated in the figure. "—" means no figure given.

| Area | Benchmark | Neon | Opus 5.5 | GPT-6.2 Sol |
| --- | --- | ---: | ---: | ---: |
| Capability indices | AA Index v5.0.1 | 61 | 59 | 57 |
| | Vals Index v2.2 | 70.9% | 70.1% | 66.1% |
| Agentic coding | CursorBench 4.1 (score) | 65.4% | 58.1% | — |
| | Terminal-Bench 4.1 (cheating-adjusted accuracy) | 65.2% | **65.8%** | 61.5% |
| | FrontierCode 2.0 (main score) | 46.2% | **47.3%** | 43.8% |
| | SWE-sweep, provider harness | 39.0% | 10.1% | 8.3% |
| | SWE-sweep, mini-SWE harness | 12.8% | 3.6% | 11.6% |
| Knowledge work | AutomationBench | 56.3% | 42.5% | 41.3% |
| | Agents' Last Exam v1.1 | 75.8% | 71.6% | 73.0% |
| Science and math | RiemannBench | 84.0% | 80.0% | 80.0% |
| | Terminal-Bench-Science 0.1 | 70.5% | 63.3% | 68.0% |
| Reasoning | HLE-Diamond | 71.3% | 67.9% | 64.0% |
| Multimodal | MKA (Climb WSR) | 56.5% | 53.0% | 52.7% |
| | Chartography | 73.5% | 66.3% | **75.1%** |
| | LVBench | 89.0% | 83.7% | 87.6% |
| Long context | GraphWalks (256K to 1M, BFS F1) | 95.2% | 66.8% | 80.1% |
| Cybersecurity | CWE-Bench v2 | 70.7% | 67.1% | 66.0% |
| | SEC-bench Pro | 90.5% | — | 88.3% |
| | WebExploitBench v1.2 | 51.3% | 37.1% | — |

Bold marks the three cells where Google's figure shades a competitor as the leader. Neon leads the other 16 rows.

- The SWE-sweep provider-harness row compares Neon in Google Antigravity with each competitor in its own provider's harness. The text calls 39.0% "what the Antigravity harness unlocks." On the mini-SWE harness, the shared one, Neon leads Sol by 1.2 points.
- The text adds figures not in the table: Artificial Analysis Coding Agent Index 58.6 (#1), Agent Arena Index 1336 (#2, 4,200+ sessions), Vending-Bench 2 $16,843 (#1), AutoBaxBench hard tier 76%. The AA Index score of 61 is at **xhigh**; FrontierCode 46.2% is at the default **high**.

## Cost per task (read from `gemini_4_neon__benchmarks__aa-in.png`)

> [paraphrased] Google's chart plots AA Intelligence Index v5.0.1 against cost per task in dollars for Neon, Carbon, Opus 5.5 and GPT-6.2 Sol. Values are read off the plot and are approximate.

| Model and setting | AA Index | Cost per task |
| --- | ---: | ---: |
| Neon low | ~44 | ~$0.70 |
| Neon medium | ~55 | ~$1.90 |
| Neon high (default) | ~60 | ~$3.70 |
| Neon xhigh | 61 | ~$6.40 |
| GPT-6.2 Sol, highest point | 57 | ~$1.00 |
| GPT-6.2 Sol, lowest point | ~40 | ~$0.15 |
| Carbon, highest point | 60 | ~$7.70 |
| Opus 5.5, highest point | 59 | ~$10.00 |

- Sol's curve has five points, all at or below about $1 per task. Neon passes Sol's top score (57) only between its medium and high settings, at roughly $2–3.70 per task.
- The text claims Neon at high costs 32% less per task than Carbon, and 50–80% less than "top competing frontier models" on the Vals and Agent Arena indexes. The chart shows Sol below Neon on cost at every Neon setting.

## Safety claims (vendor's own)

- Real-time safeguards against cyber and biosecurity misuse "comparable to our Carbon protections." Refuses 1.98% of Terminal-Bench 4.0 tasks and 0% of Terminal-Bench-Science.
- 0.0% cheating on Terminal-Bench 4.0; shortcuts on 2.45% of an internal coding cheating evaluation; 0.09% misaligned action rate; 99.2% on an agent honesty evaluation.
- Under-service down 43–56% and overreach down 15–35% against Carbon, across effort levels.
- Gray Swan indirect prompt injection: 0.0% attack success at the highest thinking level with real-time safeguards.

## Capture gaps

- Model card PDF, methodology page, and the six cyber and safety charts were not captured.
- Gemini 4 Carbon and Gemini 4 Hydrogen have no source pages; their prices come only from this post's family figure.
