# Prompt Designer + Space/RAG Known Everywhere Refresh

Timestamp: 2026-06-19T11:54:15Z

User intent: make Prompt Designer and the preserve-first Space/RAG cleanup rule
known across local agents because disk space is tight.

Standing rule to remember:

- Start cleanup, archive, dedupe, disk-pressure, terminal-coordination, or "RAG what we delete" work with Prompt Designer:
  `python3 /Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py design "<task>" --json`
- Then load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`.
- Preserve first, delete last.
- Produce a metadata-only dry-run manifest before delete, move, archive, upload, Drive write, vector write, provider mutation, production deploy, or infrastructure change.
- Use `rag_action: metadata_only` by default.
- Redacted summaries or content ingestion require explicit approval for exact files or manifest IDs.
- Do not put secrets, credentials, browser/session data, service-account JSON, private document bodies, raw PII, mailbox bodies, or private prompts into RAG, manifests, logs, handoffs, or chat.
- No destructive action or vector write without approved manifest IDs or an exact approved selection rule.

Current refresh artifacts:

- All-agent packet: `/Users/emmanuelhaddad/.codex/collab/space-rag/ALL_AGENTS_SPACE_RAG_STANDING_DIRECTION.md`
- Refresh note: `/Users/emmanuelhaddad/.codex/collab/space-rag/20260619T115415Z-all-agents-prompt-designer-space-rag-refresh.md`
- Cross-agent bridge skill: `/Users/emmanuelhaddad/.agents/skills/space-rag-preservation-guard/SKILL.md`
- Fresh metadata-only manifest: `/Users/emmanuelhaddad/.codex/collab/space-rag/archive-candidates-20260619T115407Z.md`
- Plugin report: `/Users/emmanuelhaddad/.codex/collab/space-rag/plugin-recovery-report-20260619T115543Z.json`

Observed state during refresh:

- `/System/Volumes/Data`: 15 GiB available, 97% capacity.
- External archive volume `/Volumes/Fresh SanDisk SSD`: 790 GiB available.
- Archive target exists at `/Volumes/Fresh SanDisk SSD/PushingCapital_RAG_Archive`.
- RAG status is 3/3 live: local Chroma, memory-vectorize, and pc-rag-agent reachable.
- No deletion, move, archive, upload, Drive write, vector write, provider mutation, production deploy, or infrastructure change was executed.
