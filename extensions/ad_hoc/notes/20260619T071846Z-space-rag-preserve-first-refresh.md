# Space/RAG Preserve-First Refresh

Timestamp: 2026-06-19T07:18:46Z
Scope: global Pushing Capital cleanup, disk pressure, archive planning, RAG preservation, and cross-agent handoffs.

User intent: make Prompt Designer and the Space/RAG preservation rule known everywhere so agents help with disk pressure without deleting valuable context.

Standing rule:
- Start tool/plugin/RAG/session work with `/Users/emmanuelhaddad/.codex/skills/session-tool-orchestration`.
- For cleanup, deletion, pruning, deduplication, archive planning, Drive writes, vector writes, or "RAG what we delete", load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`.
- Run Prompt Designer first:
  `python3 /Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py design "<task>" --json`
- Then follow `delete-preservation-gate`, `space-rag-plugin-recovery`, and `pc-rag-vectorization-gate`.
- Produce a metadata-only dry-run manifest before any destructive action.
- Preserve/archive valuable context first.
- RAG defaults to `metadata_only`.
- Redacted summaries or content ingestion require explicit approval for exact files or manifest IDs.
- Do not delete, move, archive, upload, Drive-write, vector-write, provider-mutate, deploy, or run infrastructure changes without approved manifest IDs or an exact approved selection rule.

Current refreshed evidence:
- `/System/Volumes/Data`: about 35 GiB available, 92% capacity.
- `/Volumes/Fresh SanDisk SSD`: about 793 GiB available.
- RAG stores live: local Chroma, memory-vectorize, and pc-rag-agent.
- Refreshed all-agent standing packet: `/Users/emmanuelhaddad/.codex/collab/space-rag/ALL_AGENTS_SPACE_RAG_STANDING_DIRECTION.md`.
- Latest metadata-only dry-run manifest: `/Users/emmanuelhaddad/.codex/collab/space-rag/archive-candidates-20260619T071859Z.md`.
