# Space/RAG preservation guard hardened

The user reaffirmed that prompt designer should be known broadly and that disk
space recovery must not delete useful context without preservation.

Standing update:

- Use `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard` for
  disk pressure, cleanup, archive, dedupe, deletion, or "RAG what we delete".
- The skill now includes a global propagation block for Codex, Antigravity,
  Claude/Gemini terminals, fleet worker prompts, and handoff notes.
- Global agent configs were updated at `/Users/emmanuelhaddad/.codex/AGENTS.md`
  and `/Users/emmanuelhaddad/.config/pushingcapital/AGENTS.md`.
- For delegated cleanup work, run prompt designer first, then produce a
  metadata-only dry-run manifest, preserve/archive valuable context, and require
  approved manifest IDs or an exact approved selection rule before delete,
  move, archive, upload, Drive write, or vector write.
- RAG defaults to metadata-only. Redacted summaries or content ingestion require
  exact approval and redaction.
- Never put secrets, credential values, browser/session data, service-account
  JSON, raw private document bodies, raw PII, mailbox bodies, or private prompts
  into RAG, manifests, logs, shared files, handoffs, or chat.
