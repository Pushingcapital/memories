---
title: Claude settings warning and Antigravity sign-in
description: You had a Claude Code settings diagnosis and an Antigravity CLI sign-in prompt open in Terminal. No settings change or completed sign-in was visible.
applications: [com.apple.Terminal]
---

## Memory summary

The user’s Terminal continued to show Claude Code’s diagnosis of a recurring MCP permissions warning and an Antigravity CLI sign-in prompt. The user clicked in the Antigravity window, but neither the sign-in state nor the visible Claude settings proposal changed.

### Relevant prior context

Earlier summaries recorded that the user had signed back into Claude Code after an expired session and investigated the permissions warning. The diagnosis and Antigravity prompt had remained visible in preceding windows.

### Important non-obvious context about the user

- `/Users/emmanuelhaddad/.claude/settings.local.json` — the file Claude identified as containing the problematic `mcp__*` allow rule.
- `pc-view-m03` — the tmux session displaying the M03 “1TB SSD INTEL” Antigravity CLI lane.

## Recording summary

- Claude Code reported that the bare `mcp__*` entry used an unsupported wildcard in the server position, was skipped at load time, and caused a recurring warning. Claude had proposed removing the entry and was awaiting a decision; no edit was shown.
- Antigravity CLI remained signed out, displaying Google OAuth and Google Cloud project sign-in choices. Clicks in its Terminal window did not produce a visible selection or sign-in.
- The remaining captured events repeatedly showed those same two Terminal states.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-24T18-50-00Z/events.jsonl
- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-24T18-50-00Z/metadata.json
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-24T18-40-00-wleq-10min-memory-summary.md