# Visual Handoff restart proof

For the Visual Handoff skill/plugin, after changing macOS Screen Recording
permission or rebuilding, re-signing, or replacing a bridge app executable,
fully quit and restart the affected application before retesting. The enabled
permission toggle is configuration evidence only. Confirm runtime success from
a new entry in `~/Codex Visual Inbox/events.jsonl` and a new packet when the
operation is Capture.

Do not store or recover Mac login passwords from the clipboard, screenshots,
logs, JSON packets, Cloudflare, or automation. Authentication remains a
human-controlled Touch ID/Keychain step.
