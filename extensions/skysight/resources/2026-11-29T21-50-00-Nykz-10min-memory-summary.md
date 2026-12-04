---
title: Wispr Flow shortcuts and microphone troubleshooting
description: You investigated Wispr Flow’s keyboard shortcuts and a microphone capture problem. You also compared prompt-polishing presets while a fleet acknowledgment check remained at a security warning.
applications: [com.apple.Terminal, com.electron.wispr-flow]
---

## Memory summary

The user investigated Wispr Flow dictation on the Mac. Antigravity identified Right Option as the configured push-to-talk key, while Wispr Flow reported that its auto-detected microphone had picked up no audio. The user then tested dictation and viewed a comparison of the Prompt Engineer and Manny Voice Compiler presets. A separate fleet acknowledgment check remained at a shell security warning, with no final verification visible.

### Relevant prior context

In the preceding window, the user had asked Antigravity to find the Wispr Flow hotkey. The user was also monitoring five-Mac acknowledgment work; an earlier Cloudflare announcement had been reported published, but acknowledgment completion had not been established.

### Important non-obvious context about the user

- `~/Library/Application Support/Wispr Flow/config.json` — Antigravity identified `prefs.cache.splitKeybinds` as the source of the shortcut mappings.
- `LANE-M04` and `pc-ack-control` — identifiers for the separate fleet acknowledgment investigation.

## Recording summary

- Wispr Flow displayed a microphone warning saying no audio was detected from its auto-selected input. The user opened the microphone device controls and returned between Wispr Flow and Terminal. The visible record does not establish a final microphone fix.
- Antigravity reported that push-to-talk was **Right Option**, hands-free mode was **Right Option + Space**, and Flow Lens was **Control + Right Option**. It also listed **Left Option + 2** for Prompt Engineer and **Right Option + 3** for Manny Voice Compiler.
- After reporting the microphone problem, the user tested dictation and asked to see how the same request would look through Prompt Engineer. Antigravity displayed a structured example and a comparison with Manny Voice Compiler.
- A Gemini CLI shell approval screen continued to show an untrusted-argument warning for the `LANE-M04` acknowledgment check. Text in the proposed command claimed five-machine verification, but no executed result was visible to substantiate that claim.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-29T21-50-00Z/events.jsonl
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-29T21-40-00-VsVC-10min-memory-summary.md
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-29T21-30-00-dZAD-10min-memory-summary.md