---
title: Wispr Flow shortcut review and process check
description: You reviewed the reported Wispr Flow shortcut fix across Studio Max and Studio Ultra. The terminal later showed a process inspection, while a physical-keyboard test of the new shortcut remained unconfirmed.
applications: [com.apple.Terminal, com.apple.controlcenter]
---

## Memory summary

The user reviewed Gemini CLI’s report that Wispr Flow’s Prompt Enricher and Polish shortcuts had been moved away from Left Option on Studio Max and Studio Ultra. The reported Prompt Enricher shortcut was Control + Shift + 2; the visible recording did not independently establish that it worked from the physical keyboard. Near the end, Gemini displayed Wispr Flow process information and remained active.

### Relevant prior context

Earlier troubleshooting followed a report that Left Option + 2 failed to activate Prompt Engineer. Software-triggered tests reportedly succeeded in TextEdit, but the physical-keyboard failure remained unexplained. An earlier Gemini result reported Control + Shift + 1 through 4 as replacement shortcuts and Right Option as push-to-talk; no physical-keyboard test of the new mapping was visible.

### Important non-obvious context about the user

- `~/Library/Application Support/Wispr Flow/config.json` — the configuration examined during the shortcut investigation.
- Studio Max and Studio Ultra — both machines were included in Gemini’s reported shortcut changes.
- Control + Shift + 2 — the reported new Prompt Enricher shortcut.

## Recording summary

- In Terminal, the user selected part of Gemini’s completion message. Gemini reported that Left Option had collided with Gemini, Claude and rcmd, and that the Wispr shortcuts had been rebound on both Macs.
- The user opened macOS Control Center and toggled Live Speech off and then on. The Wi-Fi menu item displayed Wi-Fi as not enabled.
- The user returned to Terminal. Later, Gemini’s window showed an action-required state and Wispr Flow application and renderer process details for the Studio Ultra user; after another Return keypress, the window showed Gemini working. The visible events do not establish the result of that process check.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-30T02-30-00Z/events.jsonl
- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-30T02-30-00Z/metadata.json
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-30T00-10-00-Lpey-10min-memory-summary.md
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-29T18-00-00-YNeP-6h-memory-summary.md