---
title: Wispr Flow shortcut troubleshooting and Studio Ultra
description: You reviewed a Wispr Flow prompt comparison and reported that the Prompt Engineer shortcut was not working. Antigravity’s investigation stopped because its AI credit balance was too low, and you returned to Studio Ultra through Screen Sharing.
applications: [com.apple.Terminal, pro.betterdisplay.BetterDisplay, com.apple.ScreenSharing]
---

## Memory summary

The user continued troubleshooting Wispr Flow after a successful microphone test and a comparison of its prompt-polishing presets. The user reported that Left Option + 2, the configured Prompt Engineer shortcut, was not working. Antigravity began investigating but stopped with an insufficient AI credits error; a retry produced the same error. The user then returned to the Studio Ultra Screen Sharing window.

### Relevant prior context

In the preceding activity, Wispr Flow had reported no audio from its auto-selected input. Antigravity identified Right Option as push-to-talk and Left Option + 2 as the Prompt Engineer shortcut. A separate five-Mac acknowledgment check remained at an untrusted-argument warning, with no completed verification visible.

### Important non-obvious context about the user

- `~/Library/Application Support/Wispr Flow/config.json` — Antigravity identified `prefs.cache.splitKeybinds` as the source of the shortcut mappings.
- HyperX QuadCast 2 — Antigravity reported switching macOS input to this microphone and subsequently observing a successful Wispr Flow dictation.
- `LANE-M04` — identifier for the separate fleet acknowledgment check visible in another Terminal window.

## Recording summary

- Terminal showed Antigravity’s comparison of the structured Prompt Engineer preset with the shorter Manny Voice Compiler preset. It identified Left Option + 2 and Right Option + 3 as their respective shortcuts.
- The visible conversation reported that the microphone issue had been traced to macOS input routing to a virtual text-to-speech device. Antigravity said it switched the default input to HyperX QuadCast 2 and confirmed a later dictation was captured.
- The user then reported that Left Option + 2 was not working and asked for it to be tested. Antigravity started investigating, but its AI credits balance was too low; the user’s retry encountered the same error. The shortcut issue remained unresolved in the visible record.
- Another Gemini CLI window still displayed a security warning about untrusted command arguments for the fleet acknowledgment work. A completion claim appeared in the proposed command, but no executed result was visible.
- The user briefly viewed BetterDisplay Console, where an entered `gemini` command had failed, then opened the Pushing Capital Studio Ultra Screen Sharing window and selected Mission Control.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-29T22-00-00Z/events.jsonl
- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-29T22-00-00Z/metadata.json
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-29T21-50-00-Nykz-10min-memory-summary.md