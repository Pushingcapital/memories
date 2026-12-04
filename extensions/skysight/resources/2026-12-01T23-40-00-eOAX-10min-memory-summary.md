---
title: Desktop tools installation and Termius forwarding review
description: You reviewed Antigravity’s Desktop Commander and Termius setup and accepted three proposed temporary-file changes. Installation remained in progress, while verification and the dynamic manager handoff were still pending.
applications: [com.google.antigravity-ide]
---

## Memory summary

The user continued the Desktop Commander and Termius setup in Antigravity on studio-max. The user accepted three proposed temporary-file changes; the visible plan still showed installation in progress, with local verification, MCP wiring, and a dynamic manager handoff not yet started.

The user also viewed and selected a pasted report about a separate Termius bridge and port-forwarding setup. That report claimed completion, but it included earlier failed commands and a port collision, so the recording does not independently establish that all tunnels worked.

### Relevant prior context

The user had asked Antigravity to install Desktop Commander and Termius on the current machine and involve the dynamic managers. An earlier audit reported that studio-max had a stale Desktop Commander installation and lacked local launchers and bridge functions; the installation step had run without visible success output.

### Important non-obvious context about the user

- **studio-max** was the target of the active desktop-tools task.
- **`@wonderwhy-er/desktop-commander`** was reported by the audit as version 0.2.45 on studio-max, pointing to a stale `_npx` cache.
- **`~/plugins/sovereign-m00-m28-suite/scripts/sovereign_global_formulas_m00_m28.py.tmp`** was among the proposed changes associated with the manager bridge work.

## Recording summary

- Antigravity displayed three files in its review panel: `~/bin/pc-desktop-commander.tmp`, `~/bin/termius.tmp`, and `~/plugins/sovereign-m00-m28-suite/scripts/sovereign_global_formulas_m00_m28.py.tmp`. The user clicked **Accept all**.
- The four-step plan showed the Desktop Commander, Termius, and manager-roster audit as done; installation on studio-max as in progress; and local installation/MCP verification and the dynamic manager handoff as not started. No later completion was visible.
- The user pasted, selected, and cleared a lengthy prior Antigravity transcript from the message input. Its report described a Termius API Bridge container bound to `127.0.0.1:18082`, a team host roster, and 14 forwarding rules. It also recorded UI state problems and failed commands following a collision on local port `18924`; its final claim of end-to-end verification should therefore be treated as a reported result rather than independently confirmed state.
- The same pasted report said an Estate Machines AI Studio draft contained device-control changes with 17 unit tests passing, while the published version remained on an earlier snapshot. This was a claim in the displayed transcript, not a new deployment observed in this window.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-12-01T23-40-00Z/events.jsonl
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-12-01T23-10-00-LvKm-10min-memory-summary.md
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-12-01T23-20-00-pXuH-10min-memory-summary.md