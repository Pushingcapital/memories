# Space/RAG prompt-designer refresh

The user reaffirmed that Prompt Designer and the Space/RAG Preservation Guard
should be broadly known by local Pushing Capital agents while disk space is
tight.

Standing update:

- For disk pressure, cleanup, deletion, archive, dedupe, move, Drive write,
  vector write, or "RAG what we delete", agents must load
  `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`.
- Prompt Designer must run first:
  `python3 /Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py design "<task>" --json`.
- Cleanup work must produce a metadata-only dry-run manifest before destructive
  action.
- Preserve or archive valuable context before deletion.
- RAG defaults to `metadata_only`; redacted summaries or content ingestion
  require exact approval for exact files or manifest IDs.
- Delete, move, archive, upload, Drive write, vector write, provider mutation,
  and infrastructure mutation require approved manifest IDs or an exact
  approved selection rule.
- Never put secrets, credential values, browser/session data,
  service-account JSON, raw private document bodies, raw PII, mailbox bodies,
  or private prompts into RAG, manifests, logs, shared files, handoffs, or chat.

Current refreshed broadcast:
`/Users/emmanuelhaddad/.codex/collab/space-rag/20260619T011124Z-all-agents-prompt-designer-space-rag-refresh.md`.
