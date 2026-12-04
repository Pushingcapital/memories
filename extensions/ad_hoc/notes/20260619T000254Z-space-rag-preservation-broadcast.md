# Space/RAG preservation broadcast

The user asked to make the Prompt Designer plugin and preserve-first cleanup
skill known broadly because disk space is tight, and to "RAG what we delete"
without losing valuable context.

Standing rule for future agents:

- Start substantial cleanup, RAG, terminal coordination, or cross-agent handoff
  work with `/Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py`.
- For disk pressure, cleanup, deletion, pruning, deduplication, archive
  planning, moves, Drive writes, vector writes, or "RAG what we delete", load
  `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`.
- Preserve first, delete last.
- Build a metadata-only dry-run manifest before any destructive action.
- Preserve/archive valuable context before deletion.
- Use `rag_action: metadata_only` by default.
- Redacted summaries or content ingestion require explicit approval for exact
  files or manifest IDs.
- Do not delete, move, archive, upload, Drive-write, vector-write, or mutate
  providers without approved manifest IDs or an exact approved selection rule.
- Never put secrets, credentials, browser/session data, service-account JSON,
  private document bodies, raw PII, mailbox bodies, or private prompts into
  RAG, manifests, logs, handoffs, or chat.

Local propagation pointers:

- Root agent config: `/Users/emmanuelhaddad/AGENTS.md`
- Codex config: `/Users/emmanuelhaddad/.codex/AGENTS.md`
- Pushing Capital config: `/Users/emmanuelhaddad/.config/pushingcapital/AGENTS.md`
- Active handoff note:
  `/Users/emmanuelhaddad/.codex/collab/space-rag/20260619T000254Z-preservation-guard-broadcast.md`
