---
layout: post
title: "This Week in AI — November 18, 2026"
date: 2026-11-18
description: "Astra gets a price cut, Gemini 4 Neon takes on Sol, Qwen reports cheaper runs with Qwen4-Max, and Perplexity prices web extraction by the page."
tags: [model-news, weekly, openai, gemini, qwen, perplexity]
---

OpenAI shipped Astra 6.2 and I've moved my planning over to it. Google has shipped 
another model, Gemini 4 Neon.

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

## Gemini 4 Neon beats Sol on Google's chart, at a price

Google released Gemini 4 Neon on November 18. It sits between Carbon and Hydrogen in the Gemini 4 family and costs US$3 per million input tokens and $15 per million output tokens. That's 50% more than GPT-6.2 Sol at standard rates.

Google's chart plots scores on the Artificial Analysis Intelligence Index against the average cost of a task. Reading the points off that chart, Sol tops out at about 57 for roughly $1 per task. Neon scores about 55 at medium thinking effort for $1.90. Turning it up to high gets you about 60 for $3.70. At the highest setting, another $2.70 buys about one more point.

I'd pick Sol at those prices. The exception worth watching is a job with a very long input. Google lists the same rate across Neon's million-token window. Once a request crosses Sol's 272,000-input-token threshold, Sol charges $4 per million input tokens to Neon's $3, and both charge $15 per million output tokens.

**More info:**

- [**Gemini 4 Neon announcement (Nov 18)**](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) — Google's prices, benchmark results, and chart showing what each thinking setting costs per task.

## Qwen4-Max costs less, and its coding results depend on the task

Alibaba released Qwen4-Max, the first model in its Qwen4 family, on November 15. Max is available through QwenCloud, takes text, images, and video, and has a million-token context window. If you want to run Qwen4 yourself, Alibaba says it plans to release weights for smaller models in the family. Max is hosted.

**More info:**

- [**Qwen4-Max announcement (Nov 15)**](https://qwen.ai/blog?id=qwen4-max) — Qwen's benchmark results, cost comparison, and plans for smaller models.
- [Qwen4-Max on QwenCloud (checked Nov 18)](https://www.qwencloud.com/models/qwen4-max) — regional API prices and limits.

## Perplexity charges a dollar to extract text from 1,000 web pages

You can send up to ten URLs at once and get back the main text of each page as Markdown or HTML, along with links and metadata. If you supply a search query, the API can also return relevant passages in the page's own words. Each URL gets its own status, and Perplexity charges US$1 per 1,000 successful URLs.

By default, Perplexity can serve a copy it fetched in the past two days. If you're checking a price that might have changed this morning, set `max_age_seconds` to `0` to request a live fetch. The response tells you when Perplexity fetched the page.

In Perplexity's evaluation, a model judge rated 92.3% of the results usable across 1,000 URLs drawn from real agent requests. I'd start with the two pages that sent me back to my browser this week.

**More info:**

- [**Perplexity Context API announcement (Nov 17)**](https://www.perplexity.ai/hub/blog/context-api-extracts-full-context-from-any-web-page) — pricing, page extraction, and how Perplexity evaluated the results.
- [Context API quickstart (checked Nov 18)](https://docs.perplexity.ai/docs/context/quickstart) — how to submit URLs and read the response.

## What I'm actually using

Right now I plan with Astra 6.2 and then I build with Fable 5.2, Opus 5.5, and open models through OpenRouter.

I would love to run more work through Codex, but the lack of "mods" makes it hard to supervise running work.
