# Space/RAG Prompt Designer Standing Rule

User asked to make the prompt designer plugin known broadly and to prevent
space recovery from deleting useful context without a RAG-safe preservation
record.

Standing rule for future agents:

- For substantial cleanup, archive, disk-pressure, RAG, plugin/tooling, or
  cross-agent coordination work, start with
  `/Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py`.
- For anything involving deletion, pruning, deduplication, archiving, moving
  files, or "RAG what we delete", load
  `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`.
- Preserve first, delete last.
- Build a metadata-only manifest before any destructive or archive action.
- Do not read private document bodies just to prioritize cleanup.
- Never put secrets, credential values, browser/session data, service-account
  JSON, raw private document bodies, raw PII, mailbox bodies, or private
  prompts into RAG, manifests, logs, shared files, or chat.
- RAG action defaults to `metadata_only`. Redacted summaries and full content
  ingestion require explicit approval for exact files or manifest IDs.
- No file delete, move, archive, Drive write, or vector write should run
  without an approved dry-run packet.
