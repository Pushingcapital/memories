---
title: Antigravity follow-up on shared state and tool limits
description: You followed up in Antigravity on a Gemini tool-limit investigation and asked for the work’s state and responses to be available more broadly. Antigravity was processing your voice message when the visible activity ended.
applications: [com.termius-dmg.mac, com.google.antigravity-ide]
---

## Memory summary

The user returned from Termius to an Antigravity conversation about the Google Cloud function-declaration limit. A displayed response reported that a studio-max end-to-end test had moved from `400 INVALID_ARGUMENT` to `VERIFIED_UNDER_512_OK`; this was an Antigravity report, not independently verified in the recording. The user then sent a voice message expressing concern that terminal-only information and changes were not reaching shared state. Antigravity was still working, and no response to that message was visible.

### Relevant prior context

The user had been configuring Docker, BetterDisplay, Desktop Commander, and Termius across multiple Macs. In an earlier Antigravity session, the user submitted a Google Cloud API error stating that a request exceeded the limit of 512 function declarations; the investigation was still processing at that point.

### Important non-obvious context about the user

- **studio-max:** The machine named in the displayed end-to-end test for the function-declaration limit.
- **Termius and Antigravity IDE:** The user moved between these apps during the ongoing multi-Mac setup and investigation.
- **Shared state:** The user’s voice message raised a concern about making the agent’s work visible beyond a single terminal session.

## Recording summary

- The user moved from Termius to Antigravity IDE, where the existing conversation displayed an end-to-end test result of `VERIFIED_UNDER_512_OK` alongside the earlier `400 INVALID_ARGUMENT` error.
- The prior response discussed a running Gemini CLI session’s cached MCP tool list and reported approximately $0.01 in costs for two Vertex AI verification probes. The recording does not independently establish the test or cost figures.
- The user recorded and sent a voice message asking that the work and its state be shared beyond the terminal. The transcription referenced launching Antigravity instead of a Gemini CLI session, though the displayed transcriptions differed on part of that transition.
- The interface showed a PreInvocation hook acknowledgement and then **Working**. No completed follow-up or further change was visible.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-12-02T01-00-00Z/events.jsonl
- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-12-02T01-00-00Z/metadata.json
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-12-02T00-30-00-VqQI-10min-memory-summary.md
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-12-02T00-10-00-sdjv-10min-memory-summary.md