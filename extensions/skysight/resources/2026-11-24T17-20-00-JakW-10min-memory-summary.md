---
title: Claude settings warning and Antigravity sign-in
description: You left Claude Code’s settings diagnosis and an Antigravity CLI sign-in prompt open in Terminal. No settings change or completed sign-in was visible.
applications: [com.apple.Terminal]
---

## Memory summary

The user’s Terminal continued to display Claude Code’s diagnosis of an invalid MCP allow rule alongside an Antigravity CLI sign-in prompt. The captured views remained unchanged, with no settings edit or sign-in selection visible.

### Relevant prior context

The user had signed back into Claude Code after an expired session and investigated a recurring permissions warning. The same diagnosis and Antigravity sign-in prompt were visible immediately beforehand.

### Important non-obvious context about the user

- `/Users/emmanuelhaddad/.claude/settings.local.json` — the file Claude identified as containing the problematic `mcp__*` allow rule.
- `pc-view-m03` — the tmux session displaying the M03 “1TB SSD INTEL” Antigravity CLI lane.

## Recording summary

- Claude Code reported that the bare `mcp__*` entry used an unsupported wildcard in the server position, was skipped at load time, and caused a recurring warning. It proposed removing that entry and was awaiting a decision; no change was shown.
- The M03 Terminal view showed Antigravity CLI signed out, with Google OAuth and Google Cloud project sign-in choices. No selection was observed.
- The 19 captured events repeatedly showed these two states without further visible interaction.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-24T17-20-00Z/events.jsonl
- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-24T17-20-00Z/metadata.json
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-24T17-10-00-RgRK-10min-memory-summary.md