---
layout: post
title: "This Week in AI — November 18, 2026"
date: 2026-11-18
description: "OpenAI cuts Astra's API price with GPT-6.2, and Alibaba releases Qwen4-Max at a lower price than its predecessor."
tags: [model-news, weekly, openai, qwen, perplexity]
---

OpenAI cut Astra’s input and output prices by a fifth this week. Alibaba went a step further in its Qwen4-Max announcement and put a dollar figure on finishing a task. That’s the number I wanted to look at more closely.

## GPT-6.2 brings Astra's price down and holds Sol's steady

OpenAI released GPT-6.2 Astra and Sol through its API on November 17. OpenAI describes Astra as its choice for the hardest projects and Sol as its everyday model. Here's what that choice costs at standard rates, in US dollars per million tokens.

| Model | Input | Cached input | Output |
| --- | ---: | ---: | ---: |
| GPT-6.2 Astra | $8 | $0.40 | $40 |
| GPT-6.2 Sol | $2 | $0.10 | $10 |

The previous Astra cost $10 for input and $50 for output. Sol keeps the price of GPT-6.1 Sol. Both new models have a 1.05-million-token context window, but a request can get more expensive well before it fills up. Once you send more than 272,000 input tokens, input and cache rates double and output costs 50% more. Those rates apply to the whole request.

If you're updating an agent, check how it handles conversation history. When you edit an earlier message or tool call, the Responses API drops prior reasoning items. OpenAI says that can increase token use and hurt answer quality. Reusable instructions also belong in a developer message at the start if you want them to qualify for caching. The API now places top-level instructions after the input.

**More info:**

- [**OpenAI API changelog (Nov 17)**](https://developers.openai.com/api/docs/changelog) — release details and discounts for jobs that can finish in the background.
- [GPT-6.2 Astra (checked Nov 18)](https://developers.openai.com/api/docs/models/gpt-6.2-astra) and [GPT-6.2 Sol (checked Nov 18)](https://developers.openai.com/api/docs/models/gpt-6.2-sol) — standard prices, long-input rates, and token limits.
- [Using GPT-6.2 (checked Nov 18)](https://developers.openai.com/api/docs/guides/latest-model) — what to change in an existing API integration.

## Qwen4-Max costs less, and its coding results depend on the task

Alibaba released Qwen4-Max, the first model in its Qwen4 family, on November 15. It takes text, images, and video, with room for a million tokens of context. You can use it through QwenCloud. If you want to run it yourself, the distinction matters. Alibaba released Max as a hosted model and says it plans to release weights for smaller Qwen4 models.

On QwenCloud's Singapore price list, a million input tokens cost US$1.50 and a million output tokens cost US$4.50, down from $2 and $6 for Qwen3.8-Max. Qwen also reports that the average cost of finishing a task on its Work360 benchmark fell from $4.43 to $1.67.

Qwen's own coding results give me a reason to look at individual tasks before picking a model. On DeepSWE, Qwen4-Max scored 75.7, just ahead of Kimi K3.1 at 75.5 and GPT-6.1 Sol at 75.2. On Terminal-Bench 4.0, which tests work at the command line, Kimi scored 67.2 to Qwen's 48.5. Qwen didn't list the models' reasoning-effort settings, and its comparison predates GPT-6.2.

**More info:**

- [**Qwen4-Max announcement (Nov 15)**](https://qwen.ai/blog?id=qwen4-max) — Qwen's benchmark results, cost comparison, and plans for smaller models.
- [Qwen4-Max on QwenCloud (checked Nov 18)](https://www.qwencloud.com/models/qwen4-max) — regional API prices and limits.

## `<Perplexity Context API headline>`

<!--
SCAFFOLD — the placeholders below render as visible text until you replace them.
.
WHAT HAPPENED: Perplexity launched the Context API on Nov 17. You send up to 10 URLs and get back,
per page: clean Markdown, HTML, the page's links (absolute, de-duplicated, in page order), and
query-based snippets (passages selected from the page in its own wording, not a summary),
plus metadata (title, author, published date, Open Graph tags).
.
HOW: a model scores each page block as content or boilerplate; only content blocks are kept.
Freshness: by default it uses Perplexity's index copy if fetched within two days, else fetches live.
  max_age_seconds: 0 forces a live fetch (prices, scores, breaking news); cache_only: true never fetches live.
  Each result says whether it came from cache or a live fetch, and when.
URLs are fetched in parallel with per-URL status, so one broken page doesn't fail the batch.
.
PRICE: US$1 per 1,000 URLs, billed only for URLs that return ok.
.
EVIDENCE: Perplexity's own evaluation (Claimed): 1,000 URLs from real agent fetch requests,
  715 sites, scored blind by an unnamed judge model.
  Context API: 92.3% usable, 87.9% fact recall, 80.3% content precision.
  Compared against Firecrawl, Exa, Parallel, Keenable, Context.dev, but the chart did not
  render in the capture, so competitor scores are NOT in hand. Don't state a ranking.
.
POSSIBLE FIRST-HAND ANGLE (from preparing this issue): the plain fetch Crux uses for research
  captures got a 403 on this very post and an empty page on the Qwen blog; both needed a
  real browser. That is the problem this API sells against. Your call whether to use it.
-->

`<what happened and substance>`

**More info:**

- [**Perplexity Context API announcement (Nov 17)**](https://www.perplexity.ai/hub/blog/context-api-extracts-full-context-from-any-web-page) — `<gloss: formats, freshness controls, price, evaluation>`
- [Context API quickstart (checked Nov 18)](https://docs.perplexity.ai/docs/context/quickstart) — `<gloss>`

## What I'm actually using

My working set includes Fable 5.1, Opus 4.8, Sonnet 5, and open models through OpenRouter. The comparison I'd like to make with this week's releases is on a terminal job I already know well. I'd count the tokens spent on retries and the time I spend checking the result. That's the price I care about when I choose a model for the next job.
