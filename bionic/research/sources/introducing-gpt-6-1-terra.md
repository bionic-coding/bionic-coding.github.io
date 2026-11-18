---
title: "Introducing GPT-6.1 Terra"
slug: introducing-gpt-6-1-terra
type: source
source_url: https://openai.com/index/introducing-gpt-6-1-terra/
source_date: null
author: "OpenAI"
captured_at: 2026-10-26
last_source_check: 2026-10-26
raw_path: research/raw/2026-10-26/introducing-gpt-6-1-terra/
previous_captures: []
static: true
tags: [openai, gpt-6-1, terra, model-news, benchmarks, pricing, computer-use]
---

# GPT-6.1 Terra

## Delivering fast and capable computer use at scale

We’re introducing **GPT-6.1 Terra**, a fast, efficient model that combines detailed visual reasoning and precise computer use alongside clearer, more natural writing. A significant step up from GPT‑5.6 Terra, it excels at the communication and computer-based tasks that fill the workday, from drafting proposals and interpreting technical drawings to filling out forms and editing videos.

Terra continues to advance the cost-intelligence frontier across our model families, providing a new balance of speed, capability, and cost. Its standard API prices are 50% lower than those of GPT-5.6 Terra and GPT-6.1 Sol, making it practical for developers to automate high-volume work, like reading incoming invoices and entering their details into accounting software. In ChatGPT Work and Codex, your plan goes further with GPT-6.1 Terra—the same usage allowance covers more tasks than with GPT‑5.6 Terra and substantially more than with GPT‑6.1 Sol or GPT‑6 Astra.

## From visual understanding to action

We measured GPT-6.1 Terra’s computer-use capabilities on **Agents’ Last Exam,** a benchmark of professional tasks that includes turning architectural drawings into a 3D model and reviewing an animated film shot by shot to create a time-coded log for a restoration team. At medium reasoning effort, GPT-6.1 Terra scores 15 percentage points higher than GPT-5.6 Terra at about one-third the cost. It even performs on par with GPT-6 Astra at only one-tenth its price per token. At max effort, Terra is over three times as token efficient as Claude Opus 5.5, and one-fourth its price per token, resulting in a ~9x lower cost per task. Terra is also much quicker, completing tasks **over three times faster** than both GPT-6 Astra and GPT-6.1 Sol.

On **MMMU-Pro**, a benchmark of visual reasoning, GPT-6.1 Terra outperforms GPT-5.6 Terra at every reasoning setting. It even nearly matches the scores of our most capable frontier model, GPT-6 Astra, and GPT-6.1 Sol at much lower cost.

**OSWorld 2.1** tests how well AI agents use desktop apps to complete multistep tasks, such as building a 3D model from a technical drawing. At medium reasoning effort, GPT-6.1 Terra surpasses GPT-5.6 Terra’s best score at a fraction of the cost per task.

## A significant step up on factuality and coding

This year, we’ve invested heavily in reducing hallucinations and factual errors produced by our models. On our internal benchmark of error-inducing prompts, the error rate at low reasoning effort fell from 53.6% with GPT-5.6 Terra to 16.7% with GPT-6.1 Terra, a drop of nearly 37 percentage points. At maximum effort, the error rate fell by 18 percentage points to 4.3%, nearly matching the rates for GPT-6 Astra and GPT-6.1 Sol.

GPT-6.1 Terra marks a substantial improvement over GPT-5.6 Terra for software engineering. **Terminal-Bench 4.0** tests how well coding agents solve problems from the command line, such as fixing a webpage whose layout shifts as it loads. At maximum reasoning effort, GPT‑6.1 Terra solves 50.3% of tasks, more than double GPT‑5.6 Terra’s published score of 21.5%. For the most complex coding tasks, GPT-6.1 Sol and GPT-6 Astra remain the better choice.

**Terminal-Bench-Science 0.1** tests how well agents use code to carry out scientific research tasks, such as tracking cell divisions in a time-lapse video. At max reasoning, GPT-6.1 Terra surpasses GPT-6.1 Sol at lower cost, coming within five points of Opus 5.5 at less than one-fifth the estimated cost.

## Safety and alignment

As we make powerful AI more efficient and accessible, we continue training, testing, and refining our safeguards. GPT‑6.1 Terra meets the Critical threshold in cybersecurity under our Preparedness Framework, and maintains the protections developed for GPT‑6 Astra.

GPT-6.1 Terra brings with it the alignment improvements of the GPT-6 series. According to our evaluations, GPT-6.1 Terra is more likely to stay within scope and honestly disclose limitations and potential blockers to the user compared to GPT-5.6 Terra. In our prompt-injection tests, GPT-6.1 Terra also showed strong resistance to malicious instructions designed to divert it from the user’s task. More detail is available in the [system card](https://deploymentsafety.openai.com/gpt-6-1-terra).

## Pricing and availability

Starting today, GPT-6.1 Terra is available to all Plus, Pro, Enterprise, and Edu users in ChatGPT Work and Codex. Developers can also access it through the OpenAI API as `gpt-6.1-terra`.

Standard API pricing is $1 per million input tokens, $0.05 per million cached input tokens, and $5 per million output tokens.

## Chart data

> [transcribed] The post's six charts render client-side from Vega-Lite specs embedded in `source.html`. The tables below copy each spec's `data.values` verbatim; only the duplicate `modelLabel` and `cost` columns are dropped. The specs name the cost field only `usd`. The prose's "~9x lower cost per task" matches reading it as US dollars per task (Opus 5.5 at 8.82 against Terra at 1.01 on Agents' Last Exam). `score` is a fraction, so 0.503 means 50.3%. All figures are OpenAI's own.

### Agents’ Last Exam v1

| model | usd | score | effort |
|---|---|---|---|
| Claude Opus 5.5 | 8.82 | 0.632 | Max |
| GPT-5.6 Terra | 0.59 | 0.402 | Low |
| GPT-5.6 Terra | 0.84 | 0.426 | Medium |
| GPT-5.6 Terra | 1.72 | 0.466 | High |
| GPT-5.6 Terra | 2.5 | 0.485 | Xhigh |
| GPT-5.6 Terra | 3.58 | 0.507 | Max |
| GPT-6 Astra | 3.55 | 0.534 | Low |
| GPT-6 Astra | 4.82 | 0.576 | Medium |
| GPT-6 Astra | 5.15 | 0.578 | High |
| GPT-6 Astra | 5.91 | 0.583 | Xhigh |
| GPT-6 Astra | 7.24 | 0.593 | Max |
| GPT-6 Luna | 0.022 | 0.363 | Low |
| GPT-6 Luna | 0.093 | 0.468 | Medium |
| GPT-6 Luna | 0.087 | 0.436 | High |
| GPT-6 Luna | 0.093 | 0.479 | Xhigh |
| GPT-6 Luna | 0.14 | 0.509 | Max |
| GPT-6.1 Sol | 0.7 | 0.524 | Low |
| GPT-6.1 Sol | 1.31 | 0.538 | Medium |
| GPT-6.1 Sol | 1.45 | 0.553 | High |
| GPT-6.1 Sol | 1.45 | 0.565 | Xhigh |
| GPT-6.1 Sol | 2 | 0.586 | Max |
| GPT-6.1 Terra | 0.16 | 0.559 | Low |
| GPT-6.1 Terra | 0.29 | 0.576 | Medium |
| GPT-6.1 Terra | 0.39 | 0.572 | High |
| GPT-6.1 Terra | 0.66 | 0.585 | Xhigh |
| GPT-6.1 Terra | 1.01 | 0.6 | Max |

### MMMU-Pro (Vision)

| model | usd | score | effort |
|---|---|---|---|
| GPT-5.6 Terra | 0.011 | 0.749 | Low |
| GPT-5.6 Terra | 0.012 | 0.764 | Medium |
| GPT-5.6 Terra | 0.014 | 0.775 | High |
| GPT-5.6 Terra | 0.02 | 0.787 | Xhigh |
| GPT-5.6 Terra | 0.079 | 0.817 | Max |
| GPT-6 Astra | 0.038 | 0.853 | Low |
| GPT-6 Astra | 0.039 | 0.853 | Medium |
| GPT-6 Astra | 0.044 | 0.864 | High |
| GPT-6 Astra | 0.051 | 0.865 | Xhigh |
| GPT-6 Astra | 0.065 | 0.867 | Max |
| GPT-6 Luna | 0.00049 | 0.735 | Low |
| GPT-6 Luna | 0.00061 | 0.751 | Medium |
| GPT-6 Luna | 0.00074 | 0.765 | High |
| GPT-6 Luna | 0.00095 | 0.779 | Xhigh |
| GPT-6 Luna | 0.0021 | 0.799 | Max |
| GPT-6.1 Sol | 0.0076 | 0.84 | Low |
| GPT-6.1 Sol | 0.0079 | 0.847 | Medium |
| GPT-6.1 Sol | 0.0088 | 0.858 | High |
| GPT-6.1 Sol | 0.01 | 0.858 | Xhigh |
| GPT-6.1 Sol | 0.013 | 0.863 | Max |
| GPT-6.1 Terra | 0.0038 | 0.837 | Low |
| GPT-6.1 Terra | 0.0041 | 0.846 | Medium |
| GPT-6.1 Terra | 0.0045 | 0.85 | High |
| GPT-6.1 Terra | 0.0055 | 0.854 | Xhigh |
| GPT-6.1 Terra | 0.012 | 0.855 | Max |

### OSWorld 2.1, offline set

| model | usd | score | effort |
|---|---|---|---|
| Claude Sonnet 5.5 | 0.68 | 0.578 | Low |
| Claude Sonnet 5.5 | 0.93 | 0.659 | Medium |
| Claude Sonnet 5.5 | 1.39 | 0.733 | High |
| Claude Sonnet 5.5 | 2.22 | 0.81 | Xhigh |
| Claude Sonnet 5.5 | 5.74 | 0.839 | Max |
| GPT-5.6 Terra | 0.44 | 0.241 | Low |
| GPT-5.6 Terra | 0.59 | 0.274 | Medium |
| GPT-5.6 Terra | 1.19 | 0.377 | High |
| GPT-5.6 Terra | 2.25 | 0.484 | Xhigh |
| GPT-5.6 Terra | 4.76 | 0.571 | Max |
| GPT-6 Astra | 2.32 | 0.633 | Low |
| GPT-6 Astra | 4.37 | 0.754 | Medium |
| GPT-6 Astra | 5.76 | 0.783 | High |
| GPT-6 Astra | 6.6 | 0.79 | Xhigh |
| GPT-6 Astra | 8.17 | 0.809 | Max |
| GPT-6 Luna | 0.02 | 0.075 | Low |
| GPT-6 Luna | 0.079 | 0.263 | Medium |
| GPT-6 Luna | 0.14 | 0.397 | High |
| GPT-6 Luna | 0.19 | 0.446 | Xhigh |
| GPT-6 Luna | 0.3 | 0.555 | Max |
| GPT-6.1 Sol | 0.38 | 0.609 | Low |
| GPT-6.1 Sol | 0.65 | 0.735 | Medium |
| GPT-6.1 Sol | 0.9 | 0.755 | High |
| GPT-6.1 Sol | 0.95 | 0.759 | Xhigh |
| GPT-6.1 Sol | 1.15 | 0.78 | Max |
| GPT-6.1 Terra | 0.36 | 0.538 | Low |
| GPT-6.1 Terra | 0.5 | 0.667 | Medium |
| GPT-6.1 Terra | 0.51 | 0.687 | High |
| GPT-6.1 Terra | 0.62 | 0.713 | Xhigh |
| GPT-6.1 Terra | 1.19 | 0.742 | Max |

### Factual error rate on difficult prompts (lower is better)

| model | usd | score | effort |
|---|---|---|---|
| GPT-5.6 Terra | 0.055 | 0.536 | Low |
| GPT-5.6 Terra | 0.061 | 0.515 | Medium |
| GPT-5.6 Terra | 0.078 | 0.411 | High |
| GPT-5.6 Terra | 0.11 | 0.339 | Xhigh |
| GPT-5.6 Terra | 0.25 | 0.223 | Max |
| GPT-6 Astra | 0.26 | 0.133 | Low |
| GPT-6 Astra | 0.29 | 0.097 | Medium |
| GPT-6 Astra | 0.43 | 0.059 | High |
| GPT-6 Astra | 0.55 | 0.046 | Xhigh |
| GPT-6 Astra | 0.66 | 0.042 | Max |
| GPT-6 Luna | 0.0025 | 0.443 | Low |
| GPT-6 Luna | 0.0035 | 0.312 | Medium |
| GPT-6 Luna | 0.0047 | 0.276 | High |
| GPT-6 Luna | 0.0061 | 0.245 | Xhigh |
| GPT-6 Luna | 0.013 | 0.184 | Max |
| GPT-6.1 Sol | 0.048 | 0.147 | Low |
| GPT-6.1 Sol | 0.056 | 0.12 | Medium |
| GPT-6.1 Sol | 0.079 | 0.066 | High |
| GPT-6.1 Sol | 0.099 | 0.055 | Xhigh |
| GPT-6.1 Sol | 0.12 | 0.044 | Max |
| GPT-6.1 Terra | 0.024 | 0.167 | Low |
| GPT-6.1 Terra | 0.029 | 0.101 | Medium |
| GPT-6.1 Terra | 0.036 | 0.077 | High |
| GPT-6.1 Terra | 0.05 | 0.05 | Xhigh |
| GPT-6.1 Terra | 0.12 | 0.043 | Max |

### Terminal-Bench 4.0

| model | usd | score | effort |
|---|---|---|---|
| Claude Sonnet 5.5 | 0.62 | 0.2 | Low |
| Claude Sonnet 5.5 | 0.68 | 0.288 | Medium |
| Claude Sonnet 5.5 | 1.46 | 0.43 | High |
| Claude Sonnet 5.5 | 4.34 | 0.615 | Xhigh |
| Claude Sonnet 5.5 | 10.44 | 0.706 | Max |
| GPT-5.6 Terra | 5.25 | 0.215 | Max |
| GPT-6 Astra | 4.93 | 0.506 | Low |
| GPT-6 Astra | 6.06 | 0.544 | Medium |
| GPT-6 Astra | 7.18 | 0.581 | High |
| GPT-6 Astra | 7.45 | 0.579 | Xhigh |
| GPT-6 Astra | 10.34 | 0.582 | Max |
| GPT-6.1 Sol | 0.76 | 0.471 | Low |
| GPT-6.1 Sol | 1.02 | 0.527 | Medium |
| GPT-6.1 Sol | 1.28 | 0.53 | High |
| GPT-6.1 Sol | 1.28 | 0.534 | Xhigh |
| GPT-6.1 Sol | 1.98 | 0.559 | Max |
| GPT-6.1 Terra | 0.24 | 0.248 | Low |
| GPT-6.1 Terra | 0.46 | 0.358 | Medium |
| GPT-6.1 Terra | 0.65 | 0.418 | High |
| GPT-6.1 Terra | 0.99 | 0.464 | Xhigh |
| GPT-6.1 Terra | 1.84 | 0.503 | Max |

### Terminal-Bench-Science 0.1

| model | usd | score | effort |
|---|---|---|---|
| Claude Opus 5.5 w/ fallbacks | 23.21 | 0.633 | Max |
| GPT-6 Astra | 11.41 | 0.554 | Low |
| GPT-6 Astra | 12.34 | 0.574 | Medium |
| GPT-6 Astra | 14.95 | 0.62 | High |
| GPT-6 Astra | 15.76 | 0.609 | Xhigh |
| GPT-6 Astra | 23.8 | 0.681 | Max |
| GPT-6.1 Sol | 1.79 | 0.437 | Low |
| GPT-6.1 Sol | 2.34 | 0.476 | Medium |
| GPT-6.1 Sol | 2.76 | 0.511 | High |
| GPT-6.1 Sol | 2.89 | 0.537 | Xhigh |
| GPT-6.1 Sol | 5.47 | 0.57 | Max |
| GPT-6.1 Terra | 0.47 | 0.243 | Low |
| GPT-6.1 Terra | 0.95 | 0.343 | Medium |
| GPT-6.1 Terra | 1.24 | 0.397 | High |
| GPT-6.1 Terra | 1.72 | 0.434 | Xhigh |
| GPT-6.1 Terra | 4.15 | 0.583 | Max |

## Capture gaps

- The page shows no publication date. The user reported the release on 2026-10-26.
- The post has no footnotes or methodology for the charts: harness, task counts, and how cost per task was computed are not stated.
- The hero figure is an image or video placeholder and was not captured.
