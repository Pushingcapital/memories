---
title: PushingPiano feature selection and release review
description: You explored PushingPiano’s controls and selected AI features in Google AI Studio. You also reviewed a release-readiness report and started a Gemini request to add the selected capabilities.
applications: [com.google.Chrome, com.openai.codex, com.apple.Terminal]
---

## Memory summary

The user explored the PushingPiano app in Google AI Studio, including its 3D piano, Charles controls, tunnels, trusted Macs, settings, and code view. The user selected a broad set of AI feature options and dictated a request to add them; Gemini was still running at the end of the recording, so the resulting changes were not visible.

A ChatGPT side-panel report identified the production service but left the release on hold because the editor’s exact GitHub sync and publishing bindings had not been verified. The report attributed the gap to unavailable browser controls and Codex browser access.

### Relevant prior context

In the preceding activity, the user had asked ChatGPT to configure PushingPiano’s tunnels. ChatGPT reported that five machine routes were configured and a signed Studio Max connection returned HTTP 200; that report was not independently verified in the recording.

### Important non-obvious context about the user

- **PushingPiano** — the Google AI Studio app under active review, presented as a 3D piano automation workspace.
- **Studio Max, Emilia, M5 MacBook Pro, iMac24, and Jarvis** — the five machines named in the preceding tunnel-configuration report.
- **`verify-trusted-macs-tailscale-v2.png`** — an image opened during the current app review.

## Recording summary

### PushingPiano exploration

- The user opened the AI Features panel, switched between Code and Preview, and explored the suggested Tailscale status feature. In the preview, the user tried execution modes, key filters, camera views, and the Inspector, Library, Tunnels, GitHub, Trusted Macs, and Settings sections. The user also selected Refresh Readiness.
- The preview showed a sample Charles goal, step-by-step and automatic modes, and a “Ready · Sample Demo” status. The user also opened export options and briefly viewed other existing Piano, terminal-control, fleet-cockpit, and Google Drive tabs.
- The user briefly opened a ChatGPT voice chat and Chrome extension settings, then retried the ChatGPT browser connection. The visible release report said the Cloud Run revision had been inspected, while the exact GitHub sync binding and republish target remained pending. It stated that the discovery had not made draft, repository, or deployment changes.

### AI feature request

- In AI Studio’s feature panel, the user selected options covering games, Three.js scenes, image creation, database and authentication, voice conversations, Google Search and Maps data, image animation, chatbot, video generation, and audio transcription. The eventual prompt also displayed music generation and a SQL database among the selected capabilities.
- The user used AI Studio speech-to-text to request adding the selected features. Gemini 4 Neon was shown running when the recording ended; no completed implementation or validation was visible.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-30T03-40-00Z/events.jsonl
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-30T03-30-00-GfNY-10min-memory-summary.md