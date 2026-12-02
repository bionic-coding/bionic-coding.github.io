---
layout: post
title: "This Week in AI — December 2, 2026"
date: 2026-12-02
description: "GLM-5.4 reaches OpenRouter, José Valim brings Lean proofs to Elixir and Erlang with Lynx, and Gemini’s new rates make Neon cheaper than Carbon."
tags: [model-news, weekly, glm, gemini]
---

GLM-5.3 has been a workhorse for me in OpenCode, today's the day that I can finally try GLM-5.4
as it's available on OpenRouter.

## GLM-5.4 lands on OpenRouter

Z.ai released GLM-5.4 on its Coding Plan on November 23. Nine days later, OpenRouter lists it as `z-ai/glm-5.4`. It has a million-token context window and accepts images as well as text. That means I can hand it a screenshot along with the code for the screen I’m working on.

The price depends on who serves the request. Z.ai’s own route on OpenRouter lists $1.40 and $4.40 respectively. Most providers should be similar to this for pricing.

- [**Z.ai’s GLM-5.4 announcement** (Nov 23)](https://z.ai/blog/glm-5.4) covers the model’s native vision and coding work.
- [OpenRouter’s GLM-5.4 listing (Dec 2)](https://openrouter.ai/z-ai/glm-5.4) breaks out the rates by provider.

## José Valim brings Lean proofs to Elixir and Erlang

One trend I’m watching is asking coding agents to write a proof alongside the code. Mistral released Leanstral in March, a coding agent built for the Lean proof assistant. José Valim, the creator of Elixir and one of the people behind Tidewave, is coming at this from the language side with his latest project, Lynx.

José gives a sorting example that gets at why the human still has a job here. Say I ask an agent to prove that the output of my sort function is in order. A function that returns an empty list every time satisfies that rule. I also want every input value to appear in the output exactly as often as it went in.

With Lynx I can write those rules in Elixir or Erlang. Lynx translates the rules and the functions they cover into Lean. A coding agent can write the proof, and Lean checks whether it holds for every input the rules allow. In an Elixir project, I can run that check alongside my tests with `mix test`.

- [**José Valim’s introduction to Lynx** (Dec 1)](https://dashbit.co/blog/formally-verifying-erlang-elixir-programs-with-lean) walks through a proof and explains which parts of the Erlang runtime Lynx models.
- [Mistral’s Leanstral announcement (Mar 16)](https://mistral.ai/news/leanstral/) describes its work on agents that write Lean proofs.

## Argon and Carbon both got too expensive for me

I can see why Google would move Argon users to Carbon. The two have always cost the same per token. On December 1, their standard API rates doubled from $2 to $4 per million input tokens and from $10 to $20 per million output tokens. Thinking tokens count toward output. At those prices, both are too expensive for the coding work I do.

- [**Google’s Gemini API pricing** (Dec 2)](https://aistudio.google.com/docs/pricing) gives the standard input and output rates.
- [Google’s API deprecation schedule (Dec 2)](https://aistudio.google.com/docs/deprecations) tracks shutdown dates and recommended replacements.

## Neon is the Gemini model I’m curious about

I keep hearing that Neon “thinks differently” from other LLMs. I’d like to give it a plan I’ve already worked through with Astra and see whether it spots something I missed. At $3 per million input tokens and $15 per million output tokens, that’s now cheaper to try with Neon than with Carbon.


- [**Google’s Gemini API pricing** (Dec 2)](https://aistudio.google.com/docs/pricing) lists Neon alongside Carbon and Argon.

## What I'm actually using

I do all my planning with Astra 6.2 in Codex now. For smaller jobs or a verification pass, I use Sol 6.2 in Codex too.

When a build needs a plan, I queue the plan and briefs in Crux and run the build in Claude Code. Fable 5.2 drives the work. Sonnet 5.5 does the implementation.

When I run out of tokens or have a second project on the go, I reach for OpenCode and open-weight models. GLM-5.3 has earned its place there. I’m excited to get 5.4 running on the next project.
