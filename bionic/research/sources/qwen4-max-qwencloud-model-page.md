---
title: "Qwen4-Max - QwenCloud"
slug: qwen4-max-qwencloud-model-page
type: source
source_url: https://www.qwencloud.com/models/qwen4-max
source_date: 2026-11-15
author: "Alibaba Cloud"
captured_at: 2026-11-18
last_source_check: 2026-11-18
raw_path: research/raw/2026-11-18/qwen4-max-qwencloud-model-page/
previous_captures: []
static: false
tags: [qwen, alibaba, qwen4, model-page, vendor-docs, pricing]
---

# Qwen4-Max (QwenCloud model page)

> [paraphrased] Browser render of the model page; the URL redirected to `?region=ap-southeast-1`, so prices are the Singapore-region list. Text is in `rendered-text.txt`. The page shows "Updated: Nov 15, 2026". UI chrome and the sample code block are summarized rather than copied.

Qwen4-Max is the next-generation flagship multimodal model in the Qwen family, combining text generation, image and video understanding, and deep reasoning. It is designed for coding, office productivity, frontend design, and complex agentic tasks. With support for web search, tool calling, and structured outputs, along with compatibility with the OpenAI and Anthropic APIs, it enables developers to build intelligent applications capable of multimodal understanding and task execution.

- Model ID: `qwen4-max`. Version tag: MAJOR. Author: Alibaba. Inference provider: alibaba-cloud-modelstudio.
- Input: text, image, video. Output: text.
- Features: prefix completion, function calling, context cache, structured outputs, batches, web search, fine-tuning.

## Pricing (per 1M tokens, ap-southeast-1)

| Item | Price |
|---|---:|
| Input | $1.50 |
| Output | $4.50 |
| Input (implicit cache) | $0.075 |
| 5-minute explicit cache creation | $1.875 |
| 1-hour explicit cache creation | $3.00 |
| Explicit cache read | $0.075 |

The page shows a single price tier with no long-context surcharge listed. For comparison, [[research/sources/qwen3-8-max-qwencloud-model-page]] lists Qwen3.8-Max at $2 input, $6 output, $0.25 implicit-cache input.

## Rate limits and context

- Context: 1M. Max input 991K (983K with thinking). Max output 131K (262K with thinking). Max reasoning 262K.
- TPM: 5,000,000.

## Built-in tools

- Responses API: code_interpreter, i2i_search, t2i_search, web_extractor, web_search.
- Anthropic API: web_fetch, web_search.

## API

The sample calls the OpenAI SDK against `https://ap-southeast-1.maas.qwencloudapi.com/compatible-mode/v1` with `model="qwen4-max"` and `extra_body={"enable_thinking": True}`, reading `reasoning` summary items and `message` items from `response.output`. A DashScope SDK tab and Chat Completions tab are also offered.
