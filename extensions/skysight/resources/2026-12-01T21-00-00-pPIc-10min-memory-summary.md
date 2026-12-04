---
title: Studio Hook and Microphone Findings
description: You reviewed Codex’s findings on Studio connectivity, session hooks, and sharing a microphone across Macs. The network path was reachable, but audio transcription remained untested and several hook components had gaps.
applications: [com.openai.codex]
---

## Memory summary

The user reviewed the completed Codex investigation into Studio hooks and microphone sharing. Codex reported that the HyperX microphone was already the default input on Studio Max, while the CalDigit TS5 was attached to Studio Ultra. Both peer Macs could reach Max’s existing push-to-talk service, but no transcription or live-audio test was performed. The hook replay produced lifecycle receipts while exposing several configuration gaps on Max.

### Relevant prior context

The user had previously asked about connecting a microphone to Studio Ultra and coordinating work across machines. A Terminal window showed a detached launch of `/Users/emmanuelhaddad/bin/pc-max-mic-bridge0`, but its operation had not been verified. The preceding Codex investigation had begun checking the hook configuration, network routes, audio devices, and dock.

### Important non-obvious context about the user

- **Studio Max, Studio Ultra, and MacBook Pro** were the machines involved in the shared microphone investigation.
- **HyperX QuadCast 2** was reported as Studio Max’s default input; **CalDigit TS5** was reported connected to Ultra.
- **`pc-universal-all-harness-hook` and `hooks.json`** were the hook components examined during the investigation.

## Recording summary

- The user opened the completed **Inspect hooks and microphone setup** response in Codex. The response identified the chat as running locally on Studio Max.
- Codex reported that the TS5 has one host: connecting the HyperX to a spare USB data port would make it available to Ultra, but the dock alone would not share the microphone across Macs. The response suggested leaving the microphone on Max for the current setup.
- Codex reported that Max reached Ultra and the MacBook Pro over Thunderbolt Bridge, and both peers reached Max’s push-to-talk service. The service was configured to return transcribed text to the requesting Mac, but had zero completed transcriptions; connectivity alone was checked, and the microphone and transcription API were not activated. The response distinguished that service from the separate audio stream needed for simultaneous live microphone access by apps on multiple Macs.
- Codex reported replaying five configured CAP-93 events in isolation and obtaining fresh local lifecycle receipts. It identified a boot helper that failed to load, a mismatched Piano hook entry point, and two missing later scripts. The BigQuery lifecycle hook skipped the `.codex` workspace during the replay.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-12-01T21-00-00Z/events.jsonl
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-12-01T20-20-00-uPxp-10min-memory-summary.md
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-12-01T20-40-00-cYad-10min-memory-summary.md