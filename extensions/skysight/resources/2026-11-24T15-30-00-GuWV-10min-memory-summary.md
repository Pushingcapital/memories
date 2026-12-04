---
title: Claude settings diagnosis and Antigravity sign-in remain open
description: You left Claude Code’s settings diagnosis and an Antigravity CLI sign-in prompt open in Terminal. No settings edit or completed sign-in was visible.
applications: [com.apple.Terminal]
---

## Memory summary

The user’s Terminal continued to show a Claude Code diagnosis of an invalid MCP allow rule and an M03 Antigravity CLI sign-in prompt. Both views remained unchanged; no approval, settings edit, login selection, or completed sign-in was visible.

### Relevant prior context

The user had signed back into Claude Code after an expired session and investigated the recurring `permissions.allow` warning. The same settings diagnosis and M03 sign-in prompt were visible in the preceding period.

### Important non-obvious context about the user

- `/Users/emmanuelhaddad/.claude/settings.local.json` — the settings file Claude identified as containing the problematic `mcp__*` allow rule.
- `pc-view-m03` — the tmux session displaying the M03 “1TB SSD INTEL” Antigravity CLI lane.

## Recording summary

- Claude Code reported that the bare `mcp__*` entry used an unsupported wildcard in the server position, was skipped at load time, and caused a recurring warning. It proposed removing that entry and was awaiting the user’s decision; no change was shown.
- The M03 Terminal view showed Antigravity CLI signed out, with Google OAuth and Google Cloud project login choices. No selection was observed.
- The captured events repeated these two states without showing further interaction.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-24T15-30-00Z/events.jsonl
- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-24T15-30-00Z/metadata.json
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-24T15-20-00-gRVF-10min-memory-summary.md