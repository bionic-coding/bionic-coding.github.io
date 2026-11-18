---
layout: post
title: "This Week in AI — October 14, 2026"
date: 2026-10-14
description: "I'm trying Gemini 4 Argon at its introductory price, and we're working on Claude Code mods for Crux as OpenCode 2 launches."
tags: [model-news, weekly, gemini, claude-code, opencode, crux]
---

I've started giving Gemini 4 Argon some of my regular work. Meanwhile, two changes to the tools I use with Crux caught my attention this week. Claude Code mods can ask me for a decision while an agent is working, and OpenCode 2 can keep a job running while I give it the next one.

## Gemini 4 Argon's introductory price runs through November

Google has made Gemini 4 Argon available through its paid API. Through November 30, a million input tokens cost US$2 and a million output tokens cost US$10, including tokens spent thinking. Reading a million cached input tokens costs US$0.10. On December 1, all three rates double.

Argon gives you a million tokens to share across the material you send, the model's reasoning, and its answer. If you fill most of that window with a codebase, you leave less room for the model to work through a question about it. Long answers also need some setup. Google's API and Cloud guides each explain how to continue generation in their respective environments.

**More info:**

- [**Gemini 4 Argon API guide (checked Oct 14)**](https://ai.google.dev/gemini-api/docs/latest-model) — availability, the shared token window, and longer generation.
- [Gemini API pricing (checked Oct 14)](https://ai.google.dev/gemini-api/docs/pricing) — current rates and the December 1 increase.
- [Cloud developer guide (checked Oct 13)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-argon) — the Cloud integration has different continuation requirements.

## Claude Code mods are coming to Crux

We're adding support for Claude Code mods in Crux. I mentioned mods last week. The distinction that matters for Crux is what a mod can do that a skill can't. A skill can tell the agent when to ask for a decision. A mod can pause a tool call and put the question in front of you.

Mods are plugins with JavaScript or TypeScript handlers that run inside Claude Code. They can respond to events, add a pane to a supported terminal or Desktop session, or run a command without waiting for another model turn. They also run with your account's access to files, processes, and the network, so it matters whose code you install.

**More info:**

- [**Claude Code mods overview (checked Oct 14)**](https://code.claude.com/docs/en/plugins/mods/overview) — what mods can do, where they run, and what access they have.
- [Mods API (checked Oct 14)](https://code.claude.com/docs/en/plugins/mods/api) — commands, session data, and model calls available to a mod.

## OpenCode 2 keeps working in the background

OpenCode 2 is out, and Crux supports it. The terminal, web interface, and desktop app now connect to a shared background service. You can give an agent another instruction while a shell command or a subagent finishes an earlier job.

Code Mode changes how the agent uses tools. It can write a short JavaScript program to call one tool, work through the results, and pass what it needs to the next. That saves it from putting every intermediate result back into the conversation.

We're planning a Crux plugin for OpenCode 2 that can customize its terminal interface, much as mods can in Claude Code. If you're bringing your own setup over from V1, check the migration guide. Most configuration, agent files, commands, and skills carry over. V1 plugins need porting, and the server API has changed.

**More info:**

- [**OpenCode 2.0 announcement (checked Oct 14)**](https://anoma.ly/notes/opencode-2-0/) — the shared service, Code Mode, background work, and plugin changes.
- [V1 migration guide (checked Oct 14)](https://opencode.ai/v2/docs/migrate-v1/) — what breaks and what should continue working.
- [V2 tools guide (checked Oct 14)](https://opencode.ai/v2/docs/tools/) — how Code Mode and background tasks work.

## What I'm actually using

Argon is earning a place in my rotation at the introductory price. My question for December is what a finished job costs once I've counted the retries and my own review time.

With Crux, the part of mods I'm most interested in is the pause. When an agent reaches a decision I need to make, I'd like to see the question while my answer can still change what it does next.
