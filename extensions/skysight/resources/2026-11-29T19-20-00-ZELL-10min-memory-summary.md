---
title: Gemini voice setup and Studio Ultra screen sharing
description: You checked Gemini’s machine context and attempted to start a voice conversation, then selected the HyperX microphone after an audio warning. You also worked through the Studio Ultra Screen Sharing connection while a fleet-connectivity plan remained visible in Terminal.
applications: [com.apple.Terminal, com.google.GeminiMacOS, com.apple.ScreenSharing]
---

## Memory summary

The user viewed Gemini’s answer identifying its environment as Studio Max, then started Antigravity voice mode. Voice mode reported that no microphone audio was detected; the user selected HyperX QuadCast 2, after which the interface displayed that it was using that microphone. The user then switched to the Studio Ultra Screen Sharing window. The remote activity’s purpose and outcome were not visible.

A separate Gemini CLI session displayed a proposed plan to address five-Mac SSH connectivity and Studio Max bridge forwarders. The recording did not show those changes being executed.

### Relevant prior context

In the preceding activity, the user had reopened Studio Ultra Screen Sharing after configuring BetterDisplay. Separately, the Piano Science Overview feature branch had been pushed and PR #2 opened, but the pull request had merge conflicts that were still being resolved. The user had also asked a Gemini conversation which machine it was using.

### Important non-obvious context about the user

- **HyperX QuadCast 2** — the microphone selected after Gemini voice mode reported no audio; the recording does not establish whether audio subsequently worked.
- **Studio Max and Studio Ultra** — Gemini identified its environment as Studio Max, while the user also had a separate Studio Ultra Screen Sharing connection with control enabled.
- `~/.local/bin/studio_max_bridge_forwarders.py` — the script named in the visible fleet-connectivity plan for services on ports 8000, 8865, and 8858.

## Recording summary

- Terminal showed a Gemini CLI session that had inspected `pc-local-api/app.py` and displayed a plan for SSH access among the Macs and bridge-forwarder updates. The plan was visible as proposed work; no completion or validation appeared.
- In the Gemini conversation “Resubscribe to Ultra Plan,” the agent answered the user’s machine-context question by identifying Studio Max, the `emmanuelhaddad` home directory, and its network interfaces.
- The user started Antigravity voice mode. The interface changed from connecting to listening but warned that no microphone audio was detected. The user opened the microphone selector and selected HyperX QuadCast 2; Gemini confirmed the selection on screen.
- The user switched to the “Pushing Capital Studio Ultra” Screen Sharing window. Screen control was enabled, while dynamic resolution and HDR were unavailable for that standard connection. Some text was entered on the shared screen, but the target application and result were not visible.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-29T19-20-00Z/events.jsonl
- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-29T19-20-00Z/metadata.json
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-29T19-00-00-bBXq-10min-memory-summary.md
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-29T19-10-00-tdEh-10min-memory-summary.md