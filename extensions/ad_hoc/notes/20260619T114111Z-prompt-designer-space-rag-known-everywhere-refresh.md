---
updated_at: 2026-06-19T11:41:11Z
cwd: /Users/emmanuelhaddad
thread_id: ad-hoc-note-20260619T114111Z
---

# Prompt Designer + Space/RAG Preservation Refresh

The user explicitly requested that Prompt Designer and the Space/RAG
Preservation Guard be known everywhere because local disk space is tight.

Standing rule:

- For substantial prompts, cleanup plans, RAG work, terminal coordination,
  Cloudflare/site truth work, or cross-agent handoffs, run Prompt Designer
  first:
  `python3 /Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py design "<task>" --json`
- For disk pressure, cleanup, deletion, pruning, deduplication, archive
  planning, or "RAG what we delete", load:
  `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`
- Preserve first, delete last.
- Produce a metadata-only dry-run manifest before any destructive action.
- Preserve/archive valuable context before deletion.
- Use `rag_action: metadata_only` by default.
- Redacted summaries or content ingestion require explicit approval for exact
  files or manifest IDs.
- Do not delete, move, archive, upload, Drive-write, vector-write,
  `brain_store`, memory-vectorize write, provider mutation, production deploy,
  or infrastructure change without approved manifest IDs or an exact approved
  selection rule.
- Never put secrets, credentials, browser/session data, service-account JSON,
  private document bodies, raw PII, mailbox bodies, or private prompts into RAG,
  manifests, logs, handoffs, memory, or chat.

Current evidence at refresh:

- `/System/Volumes/Data` was at 98% capacity with about 12 GiB free.
- `/Volumes/Fresh SanDisk SSD` had about 790 GiB free.
- RAG status was 3/3 live: local Chroma, memory-vectorize, and pc-rag-agent.
- Refreshed quick metadata-only manifest:
  `/Users/emmanuelhaddad/.codex/collab/space-rag/archive-candidates-20260619T114111Z.md`
  with 8 candidates totaling 0.66 GiB. It read metadata only and performed no
  delete, move, archive, upload, vector write, or provider mutation.

Propagation points refreshed or verified:

- `/Users/emmanuelhaddad/.codex/collab/space-rag/ALL_AGENTS_SPACE_RAG_STANDING_DIRECTION.md`
- `/Users/emmanuelhaddad/AGENTS.md`
- `/Users/emmanuelhaddad/.codex/AGENTS.md`
- `/Users/emmanuelhaddad/.config/pushingcapital/AGENTS.md`
- `/Users/emmanuelhaddad/GEMINI.md`
- `/Users/emmanuelhaddad/.gemini/GEMINI.md`
- `/Users/emmanuelhaddad/CLAUDE.md`
- `/Users/emmanuelhaddad/.claude/CLAUDE.md`
- `/Users/emmanuelhaddad/claude-home/CLAUDE.md`
- `/Users/emmanuelhaddad/.cline/AGENTS.md`
- `/Users/emmanuelhaddad/.kilo/AGENTS.md`
- `/Users/emmanuelhaddad/.cursorrules`

