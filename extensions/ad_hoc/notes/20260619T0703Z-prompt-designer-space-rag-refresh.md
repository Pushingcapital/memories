# Prompt Designer + Space/RAG Preservation Refresh

The user again asked to make the Prompt Designer skill/plugin known everywhere,
because disk space is tight and future agents must not delete valuable context by
default. Treat this as the current standing rule for cleanup, archive, dedupe,
deletion, Drive-write, vector-write, provider-mutation, production-deploy, or
"RAG what we delete" work.

- Load `/Users/emmanuelhaddad/.codex/skills/session-tool-orchestration` for
  read-only session, tool, RAG, and storage discovery.
- Run Prompt Designer first:
  `python3 /Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py design "<task>" --json`.
- Load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`.
- Follow `delete-preservation-gate`, `space-rag-plugin-recovery`, and
  `pc-rag-vectorization-gate`.
- Preserve first, delete last. Produce a metadata-only dry-run manifest before
  any delete, move, archive, upload, Drive write, vector write, provider
  mutation, production deploy, or infrastructure change.
- Use `rag_action: metadata_only` by default. Redacted summaries or content
  ingestion require exact approval for specific manifest IDs or files.
- Do not put secrets, credentials, browser/session data, service-account JSON,
  private document bodies, raw PII, mailbox bodies, or private prompts into RAG,
  manifests, logs, handoffs, memory, or chat.

Fresh verification on 2026-06-19T07:03Z:

- Prompt Designer status: available.
- RAG status: local Chroma, memory-vectorize, and pc-rag-agent are reachable.
- Disk: `/System/Volumes/Data` has 36 GiB available at 92% capacity; external
  `/Volumes/Fresh SanDisk SSD` has 793 GiB available.
- Fresh metadata-only manifest:
  `/Users/emmanuelhaddad/.codex/collab/space-rag/archive-candidates-20260619T070223Z.md`
  with 10 dry-run candidates totaling 0.79 GiB.
- The shared charter pointers now include
  `/Users/emmanuelhaddad/pushing-platform/spawn-charter.md` and
  `/Users/emmanuelhaddad/prompt-designer/spawn-charter.md` in addition to the
  root AGENTS/GEMINI/CLAUDE/Cline/Kilo/Cursor propagation files.
