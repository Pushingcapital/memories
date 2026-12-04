---
title: BetterDisplay configuration and Studio Ultra reconnection
description: You adjusted BetterDisplay settings for the Odyssey Ark and its display group, including scaling, synchronization, and app integrations. You then reconnected to Pushing Capital Studio Ultra through Screen Sharing; some display configuration changes remained unapplied.
applications: [pro.betterdisplay.BetterDisplay, com.apple.SecurityAgent, com.apple.ScreenSharing]
---

## Memory summary

The user configured BetterDisplay for the connected Odyssey Ark, enabling display-group controls and several application integrations. The user also enabled flexible scaling and custom resolution options, but BetterDisplay reported that configuration changes required activation or a reboot and later still showed unapplied changes. The user then reconnected to Pushing Capital Studio Ultra through Screen Sharing.

### Relevant prior context

In the preceding activity, Studio Ultra Screen Sharing had shown “Sharing Ended” while the user was separately investigating Piano publishing and fleet connectivity. The Piano repository merge had encountered conflicts, with no completed publication visible.

### Important non-obvious context about the user

- **Odyssey Ark** — the connected third-party display being configured in BetterDisplay; the displayed resolution was 3008 × 1692.
- **BetterDisplay HTTP integration** — the user enabled the integrated server, which reported listening on port 55777.
- **Pushing Capital Studio Ultra** — the Screen Sharing connection reopened with screen control enabled.

## Recording summary

### BetterDisplay

- The user inspected Odyssey Ark device controls, including DDC capabilities and software image adjustments. Combined brightness was shown at 100%, with DDC control active.
- In application settings, the user enabled pre-release and internal pre-release updates, custom URL access, the HTTP server, and OSD notification dispatch. CLI integration was already enabled. BetterDisplay showed an active Pro trial with four days remaining.
- In the active Default Group, which included all connected displays, the user enabled synchronization, layout protection, UI scale matching, and updates to protected resolution configurations.
- For the Odyssey Ark, the user enabled dimming on screen saver or lock, with a displayed target of 50%. The user also enabled display system configuration editing, flexible scaling, a custom scaling range, and custom scaled resolutions.
- macOS presented authorization prompts for applying system configuration changes. BetterDisplay subsequently reported that configuration changes required reboot or activation; after further changes, it again showed unapplied system configuration changes. The recording does not establish that the final scaling configuration became active.

### Screen Sharing

- The user viewed an Emilia’s MacBook Pro Screen Sharing window, then initiated a connection to Pushing Capital Studio Ultra. The Studio Ultra shared-screen window opened with control enabled. Dynamic resolution and HDR were unavailable for the standard connection.

## Citations

- /Users/emmanuelhaddad/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/2026-11-29T19-00-00Z/events.jsonl
- /Users/emmanuelhaddad/.codex/memories/extensions/skysight/resources/2026-11-29T18-50-00-PAco-10min-memory-summary.md